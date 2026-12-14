# DrawStep — Android starter project

DrawStep is an Android drawing-tutor app prototype built with Kotlin and Jetpack Compose.

## Included in this starter
- Android project structure and Gradle configuration
- Dark Material 3 interface
- Image selection from the device gallery
- A tutorial screen with previous/next navigation
- A small local starter planner
- A basic library of tutorials for the current app session

## Important limitations
This is a **starter MVP**, not the finished AI product.

The current planner creates a generic seven-stage drawing workflow. It does not yet understand the uploaded subject, generate subject-specific step images, or save tutorials permanently after the app is closed.

Those require the next development stages:
1. Add semantic image analysis (vision-language model).
2. Add adaptive subject-specific step planning with no fixed step-count ceiling.
3. Generate a separate illustration for every step.
4. Add persistent local storage and export.
5. Add secure remote AI configuration. Never put a private API key directly in a public Android app.

## Build
Open the `DrawStep` folder in Android Studio and let Gradle sync.
Use JDK 17 and Android SDK 35.
