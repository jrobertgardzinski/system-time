# system-time

A static holder for a `java.time.Clock`, so a test could move time without an injectable clock.

## Status: superseded, kept for history

Use **`shared/adjustable-clock`** (`com.jrobertgardzinski:adjustable-clock`) instead. It does the
same job properly: `AdjustableClock` is a real `Clock` you inject, frozen at an instant you
`advance`/`set`/`reset`, backed by an `AtomicReference` so one instance can serve a whole process.
`SystemTime` here is global mutable static state and cannot be used by two tests at once.

Nothing in the estate depends on this module: it is not in `shared/estate/*.repos`, not in any
workspace aggregator, and no `pom.xml` references it. Until 2026-10-03 it also could not be built
at all — its `<parent>` named `com.jrobertgardzinski:ddd-sample:1.0-SNAPSHOT`, an artifact that
vanished when the all-in-one workspace was split and exists neither in the estate nor in `~/.m2`.
The parent is now gone and `mvn package` passes, so the module is at least honest about itself.
