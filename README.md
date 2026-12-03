# Awesome-Application-Error-Tracking

# Awesome-Application-Error-Tracking

# Awesome Application Error Tracking [![Awesome](https://awesome.re)](https://awesome.re)

Top Application Error Tracking (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source application error tracking & crash reporting software, full-stack exception monitoring & Sentry-compatible platforms, session replay & frontend error debugging suites, mobile & native crash reporting engines, OpenTelemetry observability & log-to-error aggregators, and commercial SaaS error tracking platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Full-Stack Exception Monitoring & Error Tracking Platforms (Sentry / Bugsnag Alternatives)](#full-stack-exception-monitoring--error-tracking-platforms-sentry--bugsnag-alternatives)
  - [Frontend Error Debugging, Session Replay & RUM Monitoring (TrackJS Alternatives)](#frontend-error-debugging-session-replay--rum-monitoring-trackjs-alternatives)
  - [Mobile, Desktop & Native Crash Reporting Engines](#mobile-desktop--native-crash-reporting-engines)
  - [OpenTelemetry APM & Log-Based Error Aggregation Platforms](#opentelemetry-apm--log-based-error-aggregation-platforms)
  - [Client SDKs, Source-Map Symbolication & Diagnostic Utilities](#client-sdks-source-map-symbolication--diagnostic-utilities)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Full-Stack Exception Monitoring & Error Tracking Platforms (Sentry / Bugsnag Alternatives)

* [Sentry (Self-Hosted)](https://sentry.io) - Industry-standard open-source application monitoring platform featuring real-time exception grouping, stack trace symbolication, release tracking, performance tracing, and session replay. ([Source Code](https://github.com))
* [GlitchTip](https://glitchtip.com) - Lightweight, open-source, Sentry-SDK-compatible error tracking, uptime monitoring, and application performance monitoring platform with minimal resource overhead. ([Source Code](https://gitlab.com))
* [Errbit](https://errbit.com) - Open-source, self-hosted error catcher compliant with the Airbrake API, ideal for Ruby, Rails, JavaScript, and polyglot teams. ([Source Code](https://github.com))
* [Exceptionless](https://exceptionless.com) - Real-time open-source error, feature, and log reporting platform built primarily for .NET, JavaScript, and Node.js applications. ([Source Code](https://github.com))
* [Telebugs](https://telebugs.com) - Simple, lightweight self-hosted error tracking tool compatible with Sentry SDKs for indie developers and small teams. ([Source Code](https://github.com))
* [Bugsink](https://bugsink.com) - Self-hosted error tracking application designed for zero-maintenance, single-server deployment with full Sentry SDK compatibility. ([Source Code](https://github.com))

### Frontend Error Debugging, Session Replay & RUM Monitoring (TrackJS Alternatives)

* [Highlight.io](https://highlight.io) - Open-source full-stack monitoring platform combining pixel-accurate DOM session replay, frontend/backend error tracking, logging, and distributed traces. ([Source Code](https://github.com))
* [OpenReplay](https://openreplay.com) - Self-hosted session replay and developer analytics suite capturing JavaScript console errors, uncaught exceptions, network payloads, and Redux/Vuex state. ([Source Code](https://github.com))
* [SkyWalking Client JS](https://apache.org) - Open-source browser-side RUM and exception monitoring agent tracking JS errors, promise rejections, and API failures. ([Source Code](https://github.com))
* [Grafana Faro](https://grafana.com) - Open-source frontend observability Web SDK capturing real user monitoring (RUM) telemetry, JavaScript errors, and console logs into Grafana Loki/Tempo. ([Source Code](https://github.com))

### Mobile, Desktop & Native Crash Reporting Engines

* [ACRA (Application Crash Reports for Android)](https://acra.ch) - Mature open-source library enabling Android applications to automatically send detailed crash reports and stack traces to a self-hosted backend. ([Source Code](https://github.com))
* [Google Breakpad & Crashpad](https://googlesource.com) - Cross-platform open-source crash-reporting systems for C/C++ desktop, mobile, and game applications generating minidumps for symbolication. ([Source Code](https://github.com))
* [PLCrashReporter](https://github.com) - Reliable open-source in-process crash reporting framework for iOS, macOS, and tvOS applications maintained by Microsoft.
* [Socorro (Mozilla Crash Stats)](https://github.com) - Battle-tested open-source crash ingestion, symbolication, and aggregation pipeline powering Mozilla Firefox crash reporting.

### OpenTelemetry APM & Log-Based Error Aggregation Platforms

* [SigNoz](https://signoz.io) - Open-source OpenTelemetry APM, logs, and distributed tracing platform built on ClickHouse with dedicated exception tracking and stack-trace grouping. ([Source Code](https://github.com))
* [HyperDX](https://hyperdx.io) - Developer-friendly open-source observability platform built on ClickHouse unifying session replays, error logs, metrics, and traces. ([Source Code](https://github.com))
* [Uptrace](https://uptrace.dev) - Open-source OpenTelemetry APM and error tracking tool grouping exceptions across distributed traces with SQL-like querying. ([Source Code](https://github.com))
* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining exception tracking, logs, traces, status pages, and on-call alerts. ([Source Code](https://github.com))

### Client SDKs, Source-Map Symbolication & Diagnostic Utilities

* [Sentry SDKs & Symbolicator](https://github.com) - Open-source polyglot error-capturing SDKs (Python, JS, Go, Rust, Java, Mobile) and native Rust symbolication service for minified JS source maps, dSYM, and ProGuard files.
* [OpenTelemetry Exceptions Semantic Conventions](https://opentelemetry.io) - Vendor-neutral open-source specification and SDK instrumentation for recording exception events and stack traces inside distributed spans. ([Source Code](https://github.com))
* [Better Errors & Whoops (PHP / Ruby)](https://github.com) - Popular open-source interactive stack-trace and exception inspection pages for local development debugging.

---

## SaaS / Hosted Platforms

* [Sentry](https://sentry.io) - Leading developer-first application monitoring platform offering real-time error tracking, stack trace analysis, session replay, profiling, and Seer AI root-cause fixes.
* [Datadog Error Tracking](https://datadoghq.com) - Unified error tracking solution integrated across Datadog APM, Logs, and Real User Monitoring (RUM) with Watchdog AI anomaly grouping.
* [Bugsnag (SmartBear)](https://bugsnag.com) - Enterprise application stability monitoring and error reporting platform specializing in mobile (iOS, Android, React Native, Unity), web, and backend crash analytics.
* [Rollbar](https://rollbar.com) - Continuous code improvement and real-time error monitoring platform featuring AI-assisted stack trace grouping, deploy tracking, and automated triage workflows.
* [Raygun](https://raygun.com) - Full-stack error, crash reporting, and Real User Monitoring (RUM) platform delivering code-level diagnostics and deployment impact tracking.
* [Airbrake](https://airbrake.io) - Developer-centric error and performance monitoring service providing instant exception alerts, breadcrumbs, and GitHub/Jira issue integrations.
* [Honeybadger](https://honeybadger.io) - Application health monitoring suite combining exception tracking, uptime monitoring, cron check-ins, and log management for web developers.
* [TrackJS](https://trackjs.com) - Specialized JavaScript error monitoring service capturing client-side browser exceptions, network failures, and user telemetry timelines.
* [New Relic Errors Inbox](https://newrelic.com) - Centralized error tracking workspace inside New Relic One correlating exceptions across APM services, browser RUM, mobile apps, and logs.
* [GlitchTip Cloud](https://glitchtip.com) - Managed hosted version of the open-source GlitchTip error tracking and uptime monitoring platform with drop-in Sentry SDK compatibility.
* [Firebase Crashlytics (Google)](https://google.com) - Lightweight, real-time crash reporter for iOS, Android, Flutter, and Unity applications with AI-powered issue clustering.
* [AppSignal](https://appsignal.com) - All-in-one APM, error tracking, host monitoring, and anomaly alerting platform tailored for Ruby, Elixir, Node.js, and Python applications.
* [Dynatrace Application Observability](https://dynatrace.com) - Enterprise observability platform capturing code-level exceptions, crash dumps, and Davis AI causal root-cause analysis.
* [Splunk RUM & Observability Cloud](https://splunk.com) - Full-fidelity observability suite offering JavaScript/mobile crash reporting, distributed trace correlation, and real-time alerting.
* [LogRocket](https://logrocket.com) - Frontend application monitoring platform combining pixel-perfect session replay, JavaScript error tracking, and Galileo AI issue prioritization.

---

## Contributing
