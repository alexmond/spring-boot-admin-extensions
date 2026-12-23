# Changelog

Each Spring Boot line has its own entries. Versions are `<boot-version>.<revision>`.

## 4.2.1.1 (unreleased)

- Spring Boot 4.2.1 and Spring Boot Admin 4.2.0 on the `main` line (SBA 4.1.3 -> 4.2.0). The 4.1.x line continues on the `4.1` branch.
- UI modules build with the toolchain SBA 4.2.0 uses: Node v26.15.0, npm 12.2.3, vue 3.5.47, vite 8.4.1, @vitejs/plugin-vue 6.1.1.

## 4.1.3.1 (2026-11-25)

- Spring Boot 4.1.3 (Spring Boot Admin stays 4.1.3).
- Build: Checkstyle 10.12.4 and spring-javaformat 0.0.48, the versions Spring Boot's own build uses.

## 4.1.1.1 (2026-10-06)

First release to Maven Central, on Spring Boot 4.1.1 / Spring Boot Admin 4.1.3.

- `sba-extension-environments` — an Environments page grouping applications by `info.tags.environment`.
- `sba-extension-live-metrics` — live, rolling time-series charts for any actuator metric.
- `sba-extension-store-redis` — a resilient Redis-backed `InstanceEventStore`.
- Environments: instance links are shown only for `http` / `https` registration URLs.
