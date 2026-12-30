# Gradle Integration Specification

## Scope
Execute Android builds using the Gradle Wrapper committed to the project. The wrapper is authoritative unless the user explicitly selects another supported path.

## Discovery
Inspect `gradlew.bat`, wrapper properties, settings/build scripts, AGP version, Android modules, product flavors and build types. Do not execute build logic during read-only detection.

## Build mapping
Map requested artifact and profile to explicit Gradle tasks, commonly assemble<Variant> for APK and bundle<Variant> for AAB. Resolve actual task names from project structure; never assume a single app module or variant.

## Variants and flavors
Present available build types/flavors and explain the selected variant. Do not silently change Gradle files or create signing configuration.

## Execution
Invoke `gradlew.bat` through the process supervisor with argument arrays and project root as working directory. Stream both output channels and associate events with the build job. Support offline mode only as an explicit user choice.

## Outputs
Discover output paths from Gradle build outputs and task metadata rather than relying solely on one hard-coded path. Validate file existence, non-zero size, artifact type, package identity and signature where applicable.

## Safety and failures
Warn that Gradle build scripts execute project-controlled code. Do not run elevated. Preserve wrapper files. Distinguish dependency resolution, configuration, compilation, packaging and signing failures.

## Tests and acceptance
Use fixture Android projects covering flavors, multiple modules, custom output paths, debug/release signing, missing SDK, incompatible JDK/AGP, non-ASCII paths, cancellation and invalid artifacts.
