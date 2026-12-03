# irondash (BrainLogicHub fork)

Used by the Zapia Flutter app, through `dependency_overrides`, as the source of `irondash_engine_context`
(a transitive dependency of `super_native_extensions`).

Branch `gradle9-exec-operations` is
[Sabbar-Engineering/irondash](https://github.com/Sabbar-Engineering/irondash) `main` plus one fix:

- **Android 16 KB page size** (from the Sabbar fork): builds the native library with 16 KB-aligned pages,
  which Google Play requires for Android 15+ devices. Upstream:
  [superlistapp/super_native_extensions#548](https://github.com/superlistapp/super_native_extensions/issues/548).
- **Gradle 9** (added here): Gradle 9 removed `Project.exec()`, which the bundled cargokit Gradle plugin calls,
  so the Android build fails on Flutter 3.50+. The fix runs those commands through `ExecOperations`, from
  [irondash/irondash#89](https://github.com/irondash/irondash/pull/89).

Delete this fork once upstream `irondash_engine_context` ships both fixes.
