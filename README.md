<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Animated navigation in Compose icon">
</p>

<h1 align="center">Animated navigation in Compose</h1>

<p align="center">
  Compare forward and back transitions in a Compose navigation graph.
</p>

<p align="center">
  <img alt="Android API 27+" src="https://img.shields.io/badge/Android-API%2027%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

Moving to the next screen and pressing Back can tell different visual stories. Each destination in this onboarding flow defines how it enters or leaves the screen, including what happens when you pop the back stack.

## Try it

Install Android SDK Platform 34. Use a device or emulator running API 27 or later.

```sh
sh gradlew :app:installDebug
```

Advance from Welcome to Motivation, then press Back. Compare the direction of the slide on the return trip. Move forward through Recommendations and watch how Home enters from below.

## Where to look

- [IntroNav.kt](app/src/main/java/com/tomas/repcik/jetpackcompose_animatednavigation/intro/IntroNav.kt) sets the fade, slide, expand, and shrink transitions for onboarding.
- [MainNav.kt](app/src/main/java/com/tomas/repcik/jetpackcompose_animatednavigation/MainNav.kt) sets the two-second slide into Home.

[Read the original tutorial](https://medium.com/@tomas-repcik/jetpack-compose-and-screen-transition-animations-b361fc8164cc)
