# Employee Management App

This project is the practical component (Task 2) of the Formal Individual Summative (FIS) assessment for Mobile Application Development B (MADB372). The project folder is named `RoomDatabase_MADB372_FIS`.

## Overview

The Employee Management App is a modern Android application built using Kotlin, Jetpack Compose, and Room Database. Designed following the MVVM (Model-View-ViewModel) architectural pattern, the application provides a clean separation between the data layer and the UI layer while allowing users to efficiently manage employee records through insert, view, and delete operations.

## Key Features

The application enables users to insert new employee records containing details such as full name, position or job title, department or hire year, and salary where applicable. Saved employee records are dynamically displayed in a scrollable `LazyColumn`, and users can remove specific records using clickable delete icons. All data is stored locally using Room Database so that records persist across app restarts. The user interface is built declaratively using Jetpack Compose, styled with Material Theme, structured with a `Scaffold`, and navigated using `NavController`.

## Architecture and Tech Stack

The project is written in Kotlin and uses Jetpack Compose with Material Theme for the UI toolkit. Local data persistence is handled by the Room Persistence Library using `@Entity`, `@Dao`, and `RoomDatabase`, with `ksp` or `kotlin-kapt` configured for annotation processing. State management is implemented through a `ViewModel` that exposes employee data via `StateFlow` or `LiveData` and consumes asynchronous `Flow` streams from the repository. Navigation is managed by Jetpack Navigation Compose (`NavController`), and development is carried out in Android Studio.

The codebase is organized into clean, modular packages within `app/src/main/java/com/example/roomdatabase_madb372_fis/`. The `data` package contains the Room Database class, the Singleton instance, and the DAO interfaces. The `model` package defines the `Employee` `@Entity` data class. The `repository` package abstracts access to the data sources, while the `viewmodel` package manages UI state and business logic. Finally, the `ui` package holds the Jetpack Compose screens, components, and theme files, and `MainActivity.kt` serves as the entry point and `NavController` host.

## Implementation Requirements

To fulfill the Project Setup (10 Marks) requirement, the `build.gradle` or `build.gradle.kts` file must be configured with the `kotlin-kapt` or `ksp` plugin along with Room, Jetpack Compose, and Navigation dependencies, and the codebase must maintain a clean, modular package structure.

For Data Layer Implementation (22 Marks), the project requires an `Employee` data class annotated with `@Entity` containing `id` (auto-generated primary key), `fullName`, `position`, and `department`. It also requires an `EmployeeDao` interface using `@Insert`, `@Delete`, and `@Query` annotations, and an abstract `EmployeeDatabase` class extending `RoomDatabase` that uses a Singleton pattern and exposes an abstract method returning `EmployeeDao`.

For Repository and ViewModel (18 Marks), a `Repository` class must abstract access to the data source, providing methods to insert and delete records and retrieve them as an asynchronous `Flow`. A `ViewModel` class extending `ViewModel` must expose the list of employees to the UI via `StateFlow` or `LiveData` and handle the business logic for inserting and deleting records.

For UI Layer Implementation (20 Marks), the app must implement a `MainActivity` component and Composable functions that display employee details inside a `LazyColumn`. Click events must be configured with a `Button` to insert new employees and clickable `Icon` components to delete records. The layout must use a `Scaffold`, Material Theme styling, `NavController` for navigation, nested `Row` and `Column` components with clean vertical alignment, and appropriate `Modifier` properties for padding, sizing, and alignment.

For Code Comments (5 Marks) and Project Output (10 Marks), the source code must contain clear, logical comments explaining core functionality, classes, functions, and significant logic blocks. The final application must demonstrate full CRUD functionality with clean, consistent UI styling and include clear screenshots of the working application.

## Setup and Installation

To run this project locally, open Android Studio and extract or clone the `RoomDatabase_MADB372_FIS` project folder. Select File, then Open, and choose the project root directory. Allow Gradle Sync to complete so that all required Room, Compose, and Navigation dependencies are downloaded. Once synced, run the application on an Android Emulator or a physical Android device.

## Screenshots

Before submitting, capture clean, clear screenshots of the working application—such as the home employee list and the add employee screen—and place them inside a `screenshots` folder in the project directory, updating this section with image links as needed.

## Submission Guidelines

The final submission to Canvas must be a single `.zip` file containing the project root folder named `RoomDatabase_MADB372_FIS` along with the working app screenshots. Ensure all code is clearly commented and functioning correctly before zipping. In accordance with the STADIO Artificial Intelligence Traffic Light Matrix (AITLM) policy for Task 2, if AI was used for generating outlines, feedback, or editing, evidence of all prompts and AI outputs must be included with the submission.

## Useful Resources

Additional documentation and assets can be found in the [Jetpack Compose Documentation](https://developer.android.com/compose) and on [Icons8 Android Studio App Icons](https://icons8.com/icons/set/android-studio).