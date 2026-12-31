# Changelog

### 0.7.1 2026-12-31

* Security: require `System.Security.Cryptography.Xml` 10.0.16. The version NetMQ asks for brings in a `Microsoft.Bcl.Cryptography` with a high severity vulnerability on net8.0 (GHSA-jhxf-6qff-p2jg)
* Bump `DotNetWorkQueue` dependency from 0.18.0 to 0.18.1, which updates its own packages for security fixes. See its [changelog](https://github.com/blehnen/DotNetWorkQueue/blob/master/CHANGELOG.md)

### 0.7.0 2026-11-19

* Bump `DotNetWorkQueue` dependency from 0.17.0 to 0.18.0. 0.18.0 has its own behavior changes, for example on async consumers retry rules now match the handler's own exception type. See its [changelog](https://github.com/blehnen/DotNetWorkQueue/blob/master/CHANGELOG.md)
* Bump `NetMQ` from 4.0.2.2 to 4.0.4.5
* Drop the `System.Security.Cryptography.Xml` pin. NetMQ 4.0.4.5 depends on 10.0.13 directly, which already has the GHSA-37gx-xxp4-5rgx and GHSA-w3x6-4m5h-cxqf fixes
* Bump `Microsoft.SourceLink.GitHub` from 10.0.303 to 10.0.404. Stays on 10.x because 11.0.100 brings `System.IO.Hashing` 11.0.0, which warns that it does not support net8.0
* Tests: bump `Microsoft.NET.Test.Sdk` to 18.*, `xunit.runner.visualstudio` to 4.*, `NSubstitute` to 6.* and `coverlet.collector` to 10.*
* First release published by `.github/workflows/publish.yml` with NuGet trusted publishing ([issue #22](https://github.com/blehnen/DotNetWorkQueue.TaskScheduling.Distributed.TaskScheduler/issues/22))

### 0.6.0 2026-11-16

* Bump `DotNetWorkQueue` dependency from 0.9.32 to 0.17.0 ([issue #18](https://github.com/blehnen/DotNetWorkQueue.TaskScheduling.Distributed.TaskScheduler/issues/18))
* Required for DotNetWorkQueue releases after 0.17.0, which remove the obsolete `Guard` expression overloads ([DotNetWorkQueue #418](https://github.com/blehnen/DotNetWorkQueue/issues/418)). 0.5.0 calls one, so it fails there with `MissingMethodException` when the container is built
* Pin `System.Security.Cryptography.Xml` to 9.0.21 to patch GHSA-37gx-xxp4-5rgx and GHSA-w3x6-4m5h-cxqf in the version NetMQ brings in transitively
* Bump `Microsoft.SourceLink.GitHub` to 10.0.303; 10.0.201 pulled a `Microsoft.Build.Tasks.Git` with GHSA-23fw-v26w-5fgq, which failed the build
* Drop the `OpenTelemetry.Api` pin. It existed to patch a vulnerable 1.14.0 that `DotNetWorkQueue` no longer brings; 1.16.0 now resolves transitively

### 0.5.0 2026-04-16

* Fix: `RunPoller` start race on fast `Start()` → `Dispose()` cycles — add `volatile bool _disposing` flag checked before and after `NetMQPoller` construction to prevent orphan poller creation and suppress noisy `ObjectDisposedException` log (ISSUE-025)
* Cleanup: delete `NetMqQueueApiProbeTests.cs` probe file (35 LoC, superseded by real handler tests from 0.4.0) (ISSUE-026)
* Cleanup: extract duplicated `XunitLogger`, `NextPort()`, `BeaconInterface` from 4 test files into shared `NetMqTestSupport.cs` (~80 LoC removed) (ISSUE-027)
* Docs: fix README usage example — remove incorrect `udpBroadcastPort:` named argument (actual parameter is positional) (ISSUE-030)
* Bump `DotNetWorkQueue` dependency from 0.9.31 to 0.9.32

### 0.4.0 2026-04-14

* Fix: rewrite `TaskSchedulerJobCountSync` message loop to eliminate the lock-contention deadlock between `IncreaseCurrentTaskCount` / `DecreaseCurrentTaskCount` and the legacy `ProcessMessages` loop. The old `_lockSocket` + polling pattern has been replaced with a `NetMQPoller` driving the existing `NetMQActor` plus a new `NetMQQueue<SetCountMsg>` for outbound counter updates; all socket I/O now runs on a dedicated background thread (`TaskSchedulerJobCountSync.Poller`, `IsBackground = true`) owned exclusively by the poller. Closes [issue #6](https://github.com/blehnen/DotNetWorkQueue.TaskScheduling.Distributed.TaskScheduler/issues/6).
* **Behavior change:** `TaskSchedulerJobCountSync.Start()` is now non-blocking. It still performs the host-address handshake, the ~1.1s beacon grace sleep, and the initial `BroadCast` synchronously on the caller thread, but socket-poll wiring (`ReceiveReady` handlers + `NetMQPoller` construction) is now spawned onto a dedicated background thread and `Start()` returns as soon as that thread is running. Callers that subclass or wrap `TaskSchedulerJobCountSync` should not rely on `Start()` blocking for the lifetime of the poller. The public interface signature on `ITaskSchedulerJobCountSync` is unchanged.
* `Dispose` now calls `_poller.Stop()`, joins the poller thread with a 5-second timeout (logging a warning on timeout), and disposes `_outbound`, `_actor`, and `_poller` in order. Existing socket-close error suppression (Win32 `10035` / `10054`) is preserved.
* Add unit and integration tests covering the new poller lifecycle, outbound queue draining, and shutdown timing.

### 0.3.0 2026-04-10

* **Breaking:** Drop `net48` and `net472` target frameworks; main library now targets `net10.0` and `net8.0` only (matches upstream DotNetWorkQueue 0.9.19+ which also dropped .NET Framework support)
* Bump `DotNetWorkQueue` from 0.9.14 to 0.9.31 (no API-breakage in the `ATaskScheduler`/`SmartThreadPoolTaskScheduler` surface we consume)
* Fix: replace `int.Parse` / `long.Parse` with `TryParse` guards in both `TaskSchedulerBus.OnBeaconReady` and `TaskSchedulerJobCountSync.ProcessMessages`; malformed UDP beacons and malformed `SetCount` frames are now silently dropped rather than crashing the NetMQ poller or throwing inside the message lock
* Fix: `TaskSchedulerJobCountSync._stopRequested` and `_running` fields are now `volatile`, ensuring correct cross-thread visibility of the stop signal on non-x86 hardware
* First public NuGet release as `DotNetWorkQueue.TaskScheduling.Distributed.TaskScheduler` on nuget.org
* Add NuGet packaging metadata, SourceLink (`Microsoft.SourceLink.GitHub` 10.0.201), deterministic builds, `.snupkg` symbol packages
* Add new README.md targeted at NuGet consumers, packed into the NuGet package
* Add `publish` job to GitHub Actions workflow, tag-triggered on `v*` tags, pushes `.nupkg` + `.snupkg` to nuget.org
* Deferred: lock contention in `TaskSchedulerJobCountSync.ProcessMessages` remains a known issue; see [issue #6](https://github.com/blehnen/DotNetWorkQueue.TaskScheduling.Distributed.TaskScheduler/issues/6)

### 0.2.1 2026-04-05

* Add `BeaconInterface` to `TaskSchedulerMultipleConfiguration` and `InjectDistributedTaskScheduler` (default `"loopback"`). Pass `""` on Linux — NetMQ's `"loopback"` mode binds to 127.0.0.1 but sends to 255.255.255.255, which Linux won't loop back to a loopback-bound socket, so discovery silently fails
* Fall back to `127.0.0.1` in `GetHostAddress` when `NetMQBeacon.HostName` is empty (reverse DNS failure on CI/WSL crashed URI parsing)
* Bump DotNetWorkQueue from 0.9.0 to 0.9.14
* Add Jenkinsfile with XPlat code coverage and Codecov upload
* Add `coverlet.collector` to the test project
* Add `.gitattributes` to stop line-ending drift between Windows and WSL edits

### 0.2.0 2026-03-05

* Modernize to SDK-style csproj with PackageReference (removes packages.config, app.config, AssemblyInfo.cs)
* Multi-target net10.0, net8.0, net48, and net472
* Add integration tests (xUnit, net8.0) covering local counting, two-node sync, and three-node sync
* Add AppVeyor CI (appveyor.yml)

### 0.1.1 2019-06-02

* Update all references to current
* Remove usage of ILMerge

### 0.1.0 2015-10-23

* Initial release to GitHub
