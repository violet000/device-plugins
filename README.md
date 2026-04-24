# Publish local AAR to JitPack

This repository is a minimal Gradle project that publishes a local `.aar` file with `maven-publish`.

## Current defaults

- AAR file: `DeviceAPI_ver20251103_release.aar` (in repository root)
- Artifact ID: `deviceapi`
- Group ID: `com.github.violet000` (auto-inferred on JitPack from `GITHUB_REPOSITORY`)
- Version: JitPack `$VERSION` (tag/commit requested by JitPack)

## Local verify (optional)

```bash
./gradlew -PversionName=1.0.0 publishToMavenLocal
```

If your AAR filename changes:

```bash
./gradlew -PaarFileName=xxx.aar -PversionName=1.0.0 publishToMavenLocal
```

If you need another artifact ID:

```bash
./gradlew -PartifactId=my-sdk -PversionName=1.0.0 publishToMavenLocal
```

## JitPack usage

1. Push this repo to GitHub.
2. Create a tag (for example `v1.0.0`) and push it.
3. Open JitPack and build the tag once.
4. Add dependency:

```gradle
dependencies {
    implementation "com.github.violet000:deviceapi:v1.0.0"
}
```

If you changed `artifactId`, replace `deviceapi` accordingly.
