Title: Replace Shot with AGP's built-in screenshot tests

---

## Feature Description
Replace Shot with the screenshot test suite that comes with AGP 9.5. This test suite runs screenshot tests on the JVM, so they don't need an emulator anymore. It turns `@Preview` composables into images and compares them with the reference images.

I already have this working on a branch in my fork.

## Problem/Use Case
- Shot needs an emulator to run screenshot tests. This adds a heavy step to every PR check.
- Shot doesn't work with AGP 9, so we can't upgrade. Its last release is from February 2024.

## Proposed Solution
Move our screenshot tests from Shot to the AGP screenshot test suite. Each test becomes a `@Preview` composable. CI runs them without an emulator. The commands change like this:

| | Shot | AGP test suite |
|---|---|---|
| Record | `./gradlew executeScreenshotTests -Precord` | `./gradlew :app:updateDebugScreenshotTestDefaultTestSuite` |
| Verify | `./gradlew executeScreenshotTests` | `./gradlew :app:testDebugScreenshotTestDefaultTestSuite` |
| Runs on | Emulator | JVM |

## API Design
Today, each test class extends this base class:
```kotlin
abstract class DesignScreenshotTest : ScreenshotTest {
    @get:Rule
    internal val composeTestRule: ComposeContentTestRule = createComposeRule()

    internal fun runScreenShotTest(testName: String, contents: List<DesignScreenshotTestContainer>) {
        composeTestRule.setContent {
            TrendyolTheme { DesignScreenshotTestScreen(title = testName, containers = contents) }
        }
        compareScreenshot(node = composeTestRule.onRoot(), name = testName)
    }
}
```

After the change, a preview annotation and a composable replace it:
```kotlin
@Preview(
    showBackground = true,
    backgroundColor = 0xFFFAFAFA,
    device = "spec:width=1080px,height=2295px,dpi=420", // Same specs as the API 32 Pixel 6 emulator that Shot used.
)
annotation class DesignScreenshotPreview

@Composable
fun DesignScreenshot(testName: String, contents: List<DesignScreenshotTestContainer>) {
    TrendyolTheme { DesignScreenshotTestScreen(title = testName, containers = contents) }
}
```

A test changes like this. The test body stays the same:
```diff
-internal class ButtonTest : DesignScreenshotTest() {
-    @Test
-    fun styleTest() = runScreenShotTest(
+@PreviewTest
+@DesignScreenshotPreview
+@Composable
+fun styleTest() = DesignScreenshot(
     testName = "styleTest",
     contents = listOf(
         DesignScreenshotTestContainer("Primary") { /* unchanged */ },
```

## Implementation Details
- Upgrade to AGP 9.5.2, Gradle 9.6.1 and Kotlin 2.2.21.
- Remove Shot and turn on the AGP screenshot test suite.
- Move 36 test files from `androidTest` to `screenshotTest`.
- Keep the interaction tests in `androidTest`. They still run on an emulator.
- Record new reference images on CI.
- Update the contributor docs.

## Results
These are median times from GitHub Actions in my fork.

| | Shot | AGP test suite |
|---|---|---|
| PR check on CI | 13.6 min | **9.6 min** |
| Record screenshots | 10.8 min | 4.0 min |
| Emulator needed for screenshots | Yes | No |

- All other checks still pass.
- Repeated runs give the same images.
- With a Gradle cache, the PR check takes 6.0 min.

## Pros and Cons
### Pros
- The PR check is about 4 minutes faster.
- Screenshot tests don't need an emulator.
- The test code is simpler. There is no base class or test rule.
- Contributors can see a screenshot test in the IDE preview.
- We can upgrade to AGP 9.

### Cons
- It's still experimental. A new version can change the images, so we may need to record them again.
- The first PR replaces every reference image, so the diff is big.
- It only works with previews. The interaction tests still need an emulator.
- Images on macOS and Linux are a bit different, so we should record them only on CI.
- Apps that use Komposto will need Kotlin 2.1 or newer. Today 2.0 is enough.

## Examples/References
- [Compose Preview Screenshot Testing](https://developer.android.com/studio/preview/compose-screenshot-testing)
- [pedrovgs/Shot#365](https://github.com/pedrovgs/Shot/pull/365): the draft PR for AGP 9 support in Shot
- #16: the issue about the slow screenshot workflow

## Priority/Impact
Shot blocks the AGP 9 upgrade and slows down every PR check.

- [ ] Critical - Blocking current development
- [x] High - Would significantly improve developer experience
- [ ] Medium - Nice to have improvement
- [ ] Low - Minor enhancement

## Checklist
- [x] I have searched existing issues to ensure this is not a duplicate
- [x] I have provided clear use cases and examples
- [x] I have considered the impact on existing components
- [x] I have included design specifications or references
