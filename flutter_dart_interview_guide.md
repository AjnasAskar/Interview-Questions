# Flutter & Dart Senior Developer Interview Guide

A topic-wise interview preparation guide covering Dart execution, asynchronous programming, Flutter's rendering model, layout, architecture, networking, testing, and performance. Each topic is organised as interview questions with model answers, examples, and key points to communicate clearly.

## How to use this guide

1. Read the question and answer it aloud before looking at the explanation.
2. Explain the underlying mechanism rather than memorising a definition.
3. Use the examples to demonstrate how the concept behaves in a real application.
4. For senior-level questions, discuss trade-offs, failure modes, and how you would verify a solution.

---

# 1. Dart Execution: Synchronous Code, Microtasks, and the Event Queue

## Q1. What is the execution order in Dart?

**Interview answer**

Dart executes synchronous statements on the current isolate first. Once the synchronous call stack is empty, Dart processes pending microtasks before it takes the next event from the event queue.

A simplified order is:

1. Synchronous statements.
2. Pending microtasks.
3. The next event-queue event.
4. Microtasks scheduled while handling that event.
5. The next event-queue event.

This ordering matters because microtasks have priority over ordinary event-queue work.

## Q2. What is the difference between a microtask and an event-queue task?

**Interview answer**

A microtask is scheduled to run as soon as the current synchronous work finishes and before the next event-queue event. Event-queue tasks are processed after the microtask queue has been drained.

Common scheduling APIs include:

| API | Scheduling behaviour |
|---|---|
| `scheduleMicrotask(...)` | Schedules a microtask |
| `Future.microtask(...)` | Schedules work through the microtask queue |
| `Future(...)` | Schedules its computation through the event queue |
| `Timer(...)` / `Future.delayed(...)` | Schedules timer-related event work |

A microtask queue that continuously adds more microtasks can starve event-queue work.

## Q3. Do microtasks run after Flutter has rendered a frame?

**Interview answer**

No. Microtasks are not inherently a post-frame mechanism. They are prioritised after synchronous execution and before the next event. Flutter frame scheduling has its own pipeline and timing. When code specifically needs to run after a frame, it should use an appropriate frame callback rather than assuming that a microtask means “after rendering”.

## Q4. Does all asynchronous Dart work run in the background?

**Interview answer**

No. “Asynchronous” does not automatically mean “running on another thread”. A Future describes a result that may become available later. The work that completes that Future may still execute on the current isolate. I distinguish whether the code is waiting for I/O, scheduled on a queue, or consuming CPU on the current isolate.

**Key points to remember**

- Synchronous work runs first on the current isolate.
- Microtasks are processed before the next event-queue event.
- Microtasks can starve event processing if they continually replenish the queue.
- Asynchronous APIs do not necessarily create threads or isolates.

---

# 2. `async` / `await`, Futures, and Isolates

## Q5. What exactly happens when Dart reaches `await`?

**Interview answer**

`await` suspends the current async function until the awaited Future completes. It does not stop the entire isolate and does not create a new thread. While the function is suspended waiting for an asynchronous result, the isolate can process other scheduled work.

Example:

```dart
Future<String> computeSomething() async {
  print('B');
  await Future.delayed(const Duration(seconds: 1));
  print('C');
  return 'RESULT';
}

void main() async {
  print('A');
  final result = await computeSomething();
  print(result);
  print('D');
}
```

Output:

```text
A
B
C
RESULT
D
```

`main` waits for `computeSomething()` to complete before printing the result and `D`. The isolate itself remains available to process other work during the delay.

## Q6. Does marking a function `async` move CPU-intensive work off the UI isolate?

**Interview answer**

No. The `async` keyword changes how a function handles asynchronous control flow; it does not move synchronous CPU work to another isolate.

```dart
Future<int> calculate() async {
  return expensiveCalculation();
}
```

In this example, `expensiveCalculation()` still runs synchronously on the current isolate. If it takes too long on Flutter's UI isolate, it can delay frame production and cause jank.

## Q7. When should you use an isolate?

**Interview answer**

I consider a separate isolate for CPU-intensive work that would otherwise block the UI isolate, such as expensive parsing, calculations, or data transformations. For suitable work, `Isolate.run` can return the result asynchronously:

```dart
final result = await Isolate.run(() {
  return expensiveCalculation();
});
```

Flutter's `compute` utility is another commonly used option for isolate-based computation. Its implementation details and availability can vary by platform and Flutter environment, so I check the target platform requirements.

I would not create an isolate for every Future. I first identify whether the work is CPU-bound and whether moving it provides a measurable benefit.

**Key points to remember**

- `await` suspends a function, not the whole isolate.
- Waiting for I/O is different from performing CPU-intensive work.
- `async` does not mean parallel execution.
- Use isolates for suitable CPU-bound work that would otherwise block the UI isolate.

---

# 3. `setState` and the Widget, Element, and RenderObject Trees

## Q8. What happens internally when you call `setState()`?

**Interview answer**

The callback passed to `setState` executes synchronously. Flutter then marks the associated Element as dirty so that it can be rebuilt during the frame process.

A simplified sequence is:

```text
setState()
  -> state mutation callback runs
  -> associated Element is marked dirty
  -> Flutter schedules/processes a frame
  -> State.build() runs
  -> new Widget configurations are produced
  -> Flutter reconciles them with existing Elements
  -> layout and paint run when required
```

`setState` does not synchronously rebuild the entire application or immediately execute the complete rendering pipeline. It marks the relevant part of the tree for an update.

## Q9. What is the difference between a Widget, an Element, and a RenderObject?

**Interview answer**

They have different responsibilities:

| Concept | Responsibility |
|---|---|
| **Widget** | An immutable configuration describing part of the UI. Widgets are generally inexpensive to create. |
| **Element** | The persistent instantiated location in the tree. It manages lifecycle, relationships, and `BuildContext`. A `StatefulElement` is associated with a `State` object. |
| **RenderObject** | Handles rendering responsibilities such as layout, painting, and hit testing. |

A simplified relationship is:

```text
Widget configuration
        |
        v  reconciliation
Persistent Element
        |
        v  where applicable
RenderObject
```

Not every Widget has a corresponding RenderObject. Some widgets are configuration or composition layers and create or configure other widgets.

## Q10. Does `setState()` recreate the State object?

**Interview answer**

Normally, no. Calling `setState` updates data held by the existing `State` object and marks its Element dirty. The existing State object continues through its lifecycle unless the Element is removed or replaced in a way that changes its identity.

## Q11. Is a rebuild the same as a repaint?

**Interview answer**

No. A rebuild creates new Widget configurations for the affected part of the tree. Flutter reconciles those configurations with existing Elements. Layout and paint are separate phases and only need to run when the relevant layout or visual information changes.

A rebuild does not automatically mean that every RenderObject is recreated or that every pixel on the screen is repainted.

**Key points to remember**

- Widget configurations are immutable; Elements provide persistent tree identity.
- State is associated with the Element lifecycle.
- RenderObjects perform layout, painting, and hit testing.
- Rebuild, layout, and repaint are related but distinct operations.

---

# 4. Keys and Element Identity

## Q12. Why do we use Keys in Flutter?

**Interview answer**

Keys help Flutter match a new Widget configuration to the intended existing Element during reconciliation. They are primarily about identity and preserving the correct state when widgets move, are inserted, or are removed. They are not simply a mechanism to force a rebuild.

## Q13. What can happen when same-type stateful children are reordered without keys?

**Interview answer**

Flutter generally matches same-type children at the same position when no keys identify them. Because State belongs to the Element rather than to a field such as `name`, state can remain attached to a position while the displayed data changes.

For example, suppose two counters are initially rendered in this order:

```dart
Column(
  children: const [
    Counter(name: 'A'),
    Counter(name: 'B'),
  ],
)
```

Their internal states are `A = 5` and `B = 10`. If they are reordered without keys:

```dart
Column(
  children: const [
    Counter(name: 'B'),
    Counter(name: 'A'),
  ],
)
```

The same-type children can be matched by position, so the visible result can become:

```text
B: 5
A: 10
```

The state remained with the position-matched Elements, not with the logical names.

## Q14. How do Keys solve that reordering problem?

**Interview answer**

A stable key identifies each logical child so Flutter can match it with the correct existing Element when the order changes.

```dart
Column(
  children: const [
    Counter(key: ValueKey('B'), name: 'B'),
    Counter(key: ValueKey('A'), name: 'A'),
  ],
)
```

With the keys, Flutter can preserve the state belonging to each logical child. The result remains:

```text
B: 10
A: 5
```

**Key points to remember**

- Without keys, same-type siblings may be matched by position.
- A stable key helps preserve the association between a logical item and its Element/State.
- Use keys when identity matters, especially in reorderable or dynamically changing collections.
- Keys are not a general-purpose performance switch.

---

# 5. Flutter Constraints and Layout

## Q15. Explain Flutter's layout rule: “Constraints go down, sizes go up, parents set positions.”

**Interview answer**

Flutter layout is a constraint-based process:

1. The parent passes constraints to its child.
2. The child chooses a size that satisfies those constraints and reports that size to the parent.
3. The parent decides where to position the child.

A child cannot choose an arbitrary size independently of the constraints it receives. Understanding the constraints at each level is the most reliable way to debug layout issues.

## Q16. Why is `Expanded` often needed when placing a `ListView` inside a `Column`?

**Interview answer**

A vertical `Column` lays out its non-flex children with unbounded or loose vertical constraints along its main axis. A vertical `ListView` needs a bounded height to calculate its viewport.

`Expanded` allocates the remaining bounded height from the `Column` to the `ListView`.

```dart
Scaffold(
  body: Column(
    children: [
      const Text('Header'),
      Expanded(
        child: ListView.builder(
          itemCount: 100,
          itemBuilder: (_, index) {
            return ListTile(title: Text('Item $index'));
          },
        ),
      ),
    ],
  ),
)
```

The Scaffold body provides bounded screen space. The Column lays out the header and gives the remaining main-axis space to `Expanded`, which gives the ListView a bounded viewport height.

Without an appropriate height constraint, Flutter may report:

```text
Vertical viewport was given unbounded height.
```

This is not necessarily the same problem as a `RenderFlex` overflow. The underlying issue is that the scrollable viewport has not received a bounded height.

**Key points to remember**

- Inspect the constraints passed to each parent and child.
- A vertical ListView needs a bounded height.
- `Expanded` uses the remaining available main-axis space when its parent provides bounded space.
- Do not treat every layout exception as the same kind of overflow.

---

# 6. Build, Layout, Paint, and Rasterization

## Q17. Explain the main phases of Flutter's rendering pipeline.

**Interview answer**

The phases have different responsibilities:

| Phase | Responsibility |
|---|---|
| **Build** | Produces Widget configurations for dirty parts of the tree. |
| **Layout** | Calculates sizes and positions according to constraints. |
| **Paint** | Produces drawing instructions for visual content such as text, images, shapes, and effects. |
| **Compositing / rasterization** | Composes layers and converts drawing work into pixels through the rendering pipeline and GPU-related work. |

A simplified flow is:

```text
Build -> Layout -> Paint -> Compositing / Rasterization -> Pixels
```

These phases are related, but a change does not necessarily invalidate every phase.

## Q18. What is the likely impact of changing opacity compared with changing width?

**Interview answer**

Changing opacity usually does not change the widget's geometry, so layout may not be required. It can still require paint or compositing work, depending on how the opacity is implemented and the subtree involved.

Changing a width from 200 to 500 changes geometry. If the value is driven by state, the affected configuration is updated and layout is required. Paint and rasterization may also be required to display the new result.

I would avoid claiming that every property update always triggers the entire pipeline. The actual work depends on which properties and render objects are affected.

## Q19. Does using `const` everywhere solve Flutter performance problems?

**Interview answer**

No. `const` allows compile-time constant Widget configurations to be created and reused. It can reduce unnecessary object creation and help Flutter avoid some work, but it is not a universal performance fix.

A parent rebuild does not mean every descendant must rebuild. Flutter reconciles the tree, and unchanged or constant configurations can be reused. However, `const` does not solve expensive image decoding, GPU-heavy effects, synchronous CPU work, excessive layout, or poorly scoped state updates.

**Key points to remember**

- Build, layout, paint, and rasterization are separate phases.
- A rebuild does not automatically imply full layout or full-screen repaint.
- Geometry changes generally require layout.
- `const` is useful, but performance must be diagnosed by measuring the actual bottleneck.

---

# 7. State Management and Application Architecture

## Q20. Why can one giant global `AppState` become a problem in a large application?

**Interview answer**

A single global object containing authentication, products, cart, wishlist, search, filters, and orders creates excessive coupling. It can make ownership and lifecycle unclear, widen rebuild or invalidation boundaries, complicate testing, and make changes in one feature affect unrelated features. It can also increase coordination overhead and merge conflicts in a team.

I prefer organising state around responsibility, lifecycle, and feature boundaries. Each feature should own the behaviour and state it needs and expose clear contracts to other features.

## Q21. What are the main categories of application state?

**Interview answer**

I classify state by its responsibility and source of truth:

| State category | Meaning | Example |
|---|---|---|
| **Local UI state** | Temporary presentation state | Filter panel visibility |
| **Shared client/domain state** | State shared across features or flows | Shopping cart or authenticated session |
| **Server state** | Data for which the backend is authoritative | Product catalogue or order history |
| **Persistent state** | Data retained across app restarts | User preferences or a securely managed session |
| **Derived state** | Values calculated from another source of truth | Cart total or item count |

A piece of data can span more than one category. For example, cart data may have a server representation, a local cache, and a UI projection.

## Q22. How would you classify common application data?

**Interview answer**

| Data | Typical treatment |
|---|---|
| Authentication token | Secure session/persistence mechanism; protect sensitive credentials |
| User profile | Server state with caching and synchronization |
| Shopping cart | Domain/client state; may be persisted and synchronized |
| Search query | Feature-local UI state |
| Product list | Server state with pagination, caching, and invalidation |
| Filter-panel visibility | Local UI state |
| Selected product | Navigation/UI state or route parameter |
| Wishlist | Server state with local cache or optimistic behaviour where appropriate |
| Order history | Server state with pagination and caching |

The exact design depends on product requirements, offline behaviour, and which system is authoritative.

## Q23. Why should derived state generally not be stored independently?

**Interview answer**

If a value can be calculated from an authoritative source, storing both independently creates a risk that they become inconsistent. For example, cart count and cart total can usually be derived from the cart items. I keep one source of truth and calculate projections from it where practical.

## Q24. How do you choose a state-management solution?

**Interview answer**

I choose based on application requirements rather than personal preference. I evaluate:

- State ownership and lifecycle.
- Dependency injection and testability.
- Loading, success, and error-state modelling.
- Cache and invalidation requirements.
- Rebuild granularity.
- Modularity and team familiarity.
- Observability and migration cost.

Riverpod, BLoC, Provider, and similar tools are implementation choices. They do not replace the need for a clear application architecture.

## Q25. Are state management, persistence, caching, and server state the same thing?

**Interview answer**

No. They solve different problems. State management controls how application state is represented and updated. Persistence retains selected data across restarts. Caching stores data to improve access and reduce repeated work. Server state is data owned authoritatively by a backend and may need synchronization or invalidation.

Sensitive credentials should not automatically be stored in ordinary preferences. They require an appropriate secure storage and session design.

**Key points to remember**

- Start with ownership, lifecycle, source of truth, and boundaries.
- Keep unrelated feature state separate where appropriate.
- Derive values when practical instead of maintaining duplicate sources of truth.
- Select a state-management tool after understanding the requirements.

---

# 8. Networking, Retries, and Idempotency

## Q26. Why is blindly retrying a timed-out POST request dangerous?

**Interview answer**

A timeout means the client did not receive a response within the expected time. It does not prove that the server did not process the request.

For example, a banking client sends `POST /transfer` for ₹10,000. The server processes the transfer, but the response is lost. The client sees a timeout. If it sends the transfer again as a new operation, the server may process a second transfer.

The outcome of the first request is ambiguous: it may have succeeded even though the client did not receive the response.

## Q27. What is idempotency, and how does an idempotency key help?

**Interview answer**

Idempotency means that repeating the same logical operation does not create repeated side effects. For a critical operation, the client can generate a unique operation key and send it with the request:

```http
POST /transfer
Idempotency-Key: <unique-operation-id>
```

The server records the key and the operation's result. When it receives a retry with the same key, it returns the existing result instead of executing the transfer again.

The responsibilities are:

- The client generates a key for a logical operation and reuses that same key for retries of that operation.
- The server enforces idempotency and transaction correctness.
- A genuinely new transfer must use a new key.

A client-side loading guard can reduce duplicate taps, but it cannot guarantee correctness after a timeout, network interruption, or app restart.

## Q28. What should a production retry strategy consider?

**Interview answer**

For high-risk operations, I would not blindly retry with a new operation identity. I would retry only when the operation has safe idempotency semantics and the retry policy is appropriate. If the outcome is unknown, I would query an authoritative transaction-status endpoint where available and show a pending or unknown state instead of reporting a definitive failure.

A production design should consider:

- Explicit transaction states such as initiated, pending, processing, completed, failed, and unknown.
- A transaction lookup or status endpoint.
- Authentication and authorization.
- Server-side transaction guarantees.
- Correlation/request IDs and observability.
- Secure handling of sensitive data.
- Clear user communication for ambiguous outcomes.

**Key points to remember**

- A timeout is not proof of server-side failure.
- Reuse the same idempotency key for retries of the same logical operation.
- The server must enforce idempotency for critical side effects.
- Represent unknown outcomes honestly and provide a way to verify status.

---

# 9. Flutter Testing Strategy

## Q29. What is the difference between unit, widget, integration, and end-to-end tests?

**Interview answer**

| Test type | What it verifies | Example |
|---|---|---|
| **Unit test** | A focused unit of logic or contract | Controller validation, state transitions, repository mapping, error mapping |
| **Widget test** | Observable widget behaviour and interaction | Form validation, loading indicator, error UI, button interaction |
| **Integration test** | Multiple real components working together | UI/controller/repository/API layer using a test server or controlled backend |
| **End-to-end test** | A complete user journey | Launch, sign in, reach Home, restart, and restore the session |

I use the cheapest reliable test level for each behaviour and reserve full end-to-end tests for high-value user journeys.

## Q30. Should every test mock the `ApiClient`?

**Interview answer**

No. Mocks and fakes are useful when isolating a unit, but excessive mocking can allow tests to pass while real components fail to integrate. I use mocks where isolation is valuable and integration tests to verify real boundaries between components.

## Q31. Is 100% test coverage the goal?

**Interview answer**

Not by itself. Coverage is a metric, not proof of correctness. I prioritise meaningful assertions, critical behaviour, important failure modes, and business risk rather than trying to maximise a percentage without considering what the tests actually verify.

## Q32. How would you improve a CI test suite that takes 45 minutes?

**Interview answer**

I would measure before changing the suite. My approach would be:

1. Measure duration by test category and setup cost.
2. Identify slow tests, expensive fixtures, serial dependencies, and network use.
3. Run independent tests in parallel or shards where appropriate.
4. Separate pull-request, merge, and release test stages.
5. Remove redundant tests only after assessing the risk they cover.
6. Keep fast feedback on pull requests and run slower integration or end-to-end checks at appropriate stages.

The goal is faster feedback without removing meaningful protection.

**Key points to remember**

- Test behaviour and risk at the cheapest reliable level.
- Use mocks for isolation, not as a substitute for integration coverage.
- Coverage percentage alone does not prove correctness.
- Optimise CI based on timing data and risk.

---

# 10. Flutter Performance Profiling and Optimisation

> This topic is completed as an expert synthesis because the source notes contained the diagnostic scenario and preparation questions, but no worked answer.

## Q33. A product feed has 500 products and scrolling is janky on mid-range Android devices. Is adding `const` everywhere the right fix?

**Interview answer**

No. I would not accept that diagnosis without profiling. `ListView.builder` already lazily builds items as they are needed, so simply switching to it again is not an explanation for the jank. `const` can reduce some widget-configuration work, but it cannot solve every possible bottleneck.

I would first reproduce the issue on a representative mid-range physical device in profile mode, using realistic data and images. Then I would inspect Flutter DevTools' Performance view and frame timeline to determine whether the delay is on the UI side, raster side, or caused by another resource constraint. I would optimise only after identifying the dominant cost, then profile again to verify the result.

## Q34. What would you measure first when investigating jank?

**Interview answer**

I would establish a repeatable baseline:

1. Reproduce the issue on the affected class of device, with a representative feed and realistic images.
2. Use profile mode rather than judging performance from debug mode.
3. Record frame timings and inspect slow frames in DevTools' Performance view.
4. Compare UI-thread and raster-thread work to identify which side is exceeding the frame budget.
5. Inspect memory usage, image activity, and garbage-collection behaviour when the timeline suggests memory pressure.
6. Change one suspected bottleneck at a time and compare the same scenario before and after the change.

The frame budget depends on the display refresh rate. For example, a 60 Hz display has about 16.7 ms available per frame, while a 120 Hz display has about 8.3 ms. I use the target device's actual frame budget rather than relying on one universal threshold.

## Q35. How do you distinguish UI-thread jank from raster/GPU jank?

**Interview answer**

I inspect the frame timeline in DevTools:

- **UI-side work is the likely bottleneck** when the UI portion of a slow frame is too long. I investigate expensive synchronous Dart work, excessive widget builds, layout work, and other work performed while preparing the frame.
- **Raster-side work is the likely bottleneck** when rasterisation takes too long. I investigate expensive painting, complex clipping, opacity/compositing, shadows, overdraw, large visual effects, and GPU pressure.

I do not infer the cause from the visible symptom alone. A slow frame can involve more than one source of work, so I use the timeline and targeted profiling to narrow it down.

## Q36. What would you investigate if image decoding or image rendering is suspected?

**Interview answer**

I would check:

- Whether the downloaded image dimensions are much larger than the rendered size.
- The decoded image memory cost. An uncompressed 32-bit image uses roughly four bytes per pixel, so a large source image can consume substantial memory after decoding.
- Whether appropriately sized thumbnails or server-side image transformations are available.
- Whether decode sizing hints such as `cacheWidth` and `cacheHeight` are appropriate for the target display size and platform.
- Image cache behaviour, repeated loading, and memory pressure.
- Whether image work correlates with slow frames in the performance timeline.

I would avoid downloading and decoding unnecessarily large originals for small product thumbnails. I would also validate that any resizing or caching change improves frame timing and memory use without causing unacceptable image quality or loading behaviour.

## Q37. What would you investigate if `ProductCard` rebuilds excessively?

**Interview answer**

I would first confirm the rebuild pattern using profiling and rebuild diagnostics rather than assuming that every rebuild is harmful. Then I would examine:

- Whether frequently changing state is owned too high in the widget tree.
- Whether the state subscription or provider/listener is causing the whole feed to update.
- Whether the card can be split into smaller subtrees with narrower update boundaries.
- Whether selectors or more granular subscriptions can limit updates to the widgets that actually depend on the changed value.
- Whether unnecessary state updates are being emitted.
- Whether stable keys are needed for correct item identity during insertions or reordering.

I would use `const` for genuinely static subtrees where it is appropriate, but I would not add keys or `const` indiscriminately as a substitute for understanding the rebuild cause.

## Q38. What other bottlenecks can cause a product feed to stutter?

**Interview answer**

I would consider several categories:

| Potential bottleneck | What I would investigate |
|---|---|
| UI-thread/build/layout | Expensive synchronous functions, broad rebuilds, repeated layout, costly item construction |
| Paint/raster/GPU | Complex effects, clipping, shadows, opacity layers, overdraw, expensive custom painting |
| Image decoding | Oversized source images, decode cost, image cache behaviour, decoded-memory footprint |
| Memory and garbage collection | Excessive retained objects, many large decoded images, frequent allocation, memory pressure |
| Network/image loading | Slow image responses, repeated requests, missing or ineffective caching, poor loading strategy |
| CPU-heavy processing | Parsing or transformations performed synchronously on the UI isolate |

Network delays do not always mean the UI thread is blocked, but they can still affect perceived scrolling quality if loading and placeholder behaviour are poorly designed. I separate the network symptom from frame-time evidence.

## Q39. What is your overall performance optimisation process?

**Interview answer**

My process is:

1. Reproduce the issue under realistic conditions.
2. Profile in profile mode on a representative device.
3. Identify whether the dominant cost is UI, raster/GPU, image work, memory, network, or CPU processing.
4. Form one specific hypothesis and make a targeted change.
5. Re-run the same scenario and compare frame timings, memory, and user-visible behaviour.
6. Keep the change only if the measurements show an improvement and correctness is preserved.

The senior-level principle is simple: **profile first, identify the bottleneck, optimise, and verify**.

**Key points to remember**

- `ListView.builder` is already lazy; it is not a complete performance diagnosis.
- `const` helps in specific cases but is not a universal optimisation.
- Use profile-mode measurements on representative hardware.
- Distinguish UI-side work from raster/GPU work.
- Investigate image dimensions and decoded memory, not just network file size.
- Narrow rebuild scopes only when profiling shows that rebuilds are contributing to the problem.
- Measure again after every meaningful optimisation.

## Q40. What Is a Federated Plugin?

This is where Flutter plugin architecture becomes interesting.

Initially, imagine one package containing everything:

```text 
  battery_plugin/
    lib/
    android/
    ios/
    web/
    macos/
```    

This is a traditional multi-platform plugin.

But as the plugin grows, maintaining all platforms together becomes difficult.

Flutter supports federated plugins, where implementations can live in separate packages.

---

# Final Senior-Level Revision Checklist

Use this checklist to test whether you can explain the concepts without relying on memorised definitions.

- [ ] Explain synchronous execution, microtasks, and event-queue ordering.
- [ ] Explain why `async`/`await` does not create a thread.
- [ ] Identify when CPU-heavy work should move to an isolate.
- [ ] Explain the responsibilities and lifecycles of Widgets, Elements, State, and RenderObjects.
- [ ] Demonstrate why keys matter when stateful children are reordered.
- [ ] Debug an unbounded-height ListView by tracing constraints.
- [ ] Distinguish build, layout, paint, and rasterization.
- [ ] Classify UI, domain, server, persistent, and derived state.
- [ ] Explain why a client timeout does not prove that a server operation failed.
- [ ] Describe a safe retry design using server-enforced idempotency.
- [ ] Select appropriate unit, widget, integration, and end-to-end tests.
- [ ] Diagnose jank using frame timings rather than assumptions.

# Core Interview Principles

1. Asynchronous does not mean parallel.
2. `await` suspends a function, not the isolate.
3. CPU-bound work can block the UI isolate.
4. Widgets are configurations; Elements provide persistent identity; RenderObjects perform layout and painting.
5. State is associated with Element lifecycle.
6. Keys help preserve logical identity during reconciliation.
7. Constraints go down, sizes go up, and parents set positions.
8. Build, layout, paint, and rasterization are distinct phases.
9. A rebuild does not automatically mean full layout or full-screen repaint.
10. State architecture starts with ownership, lifecycle, source of truth, and boundaries.
11. Derived state should generally be calculated from authoritative state.
12. Persistence, caching, state management, and server state are separate concerns.
13. A timeout is an ambiguous outcome, not proof of failure.
14. Idempotency for critical operations must be enforced by the server.
15. Tests should protect behaviour and risk, not chase coverage percentages.
16. Performance work begins with measurement, not assumptions.
