# Employee Management Android Application

A native Android application for managing employee records, developed as an individual academic project for **Mobile Application Development B (MADB372)** at **STADIO** in 2026.

The project focuses on local data persistence, reactive user interfaces, and clean separation of application responsibilities using the **Model-View-ViewModel (MVVM)** architecture.

## Features

The application is designed to support:

- Adding employee records.
- Viewing a dynamically updated list of employees.
- Deleting employee records.
- Storing employee information locally using Room Database.
- Displaying employee names, positions, and departments in a Jetpack Compose interface.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Kotlin | Android application development |
| Android Studio | Development environment |
| Jetpack Compose | Declarative user interface |
| Room Database (SQLite) | Local data persistence |
| MVVM | Separation of UI, state, and data responsibilities |
| ViewModel | UI state and business logic |
| Kotlin Flow / StateFlow | Asynchronous data streams and reactive state |
| Material Design | Consistent interface styling |
| Jetpack Navigation | Screen navigation |

## Architecture

The project follows an MVVM-style structure:

1. **Data model / Entity:** Represents employee information stored in Room.
2. **DAO:** Defines database operations such as insert, query, and delete.
3. **Room Database:** Provides access to the local employee database.
4. **Repository:** Abstracts data operations from the presentation layer.
5. **ViewModel:** Coordinates operations and exposes employee data to the UI.
6. **Compose UI:** Displays employee records and handles user interactions.

The assignment specifies an auto-generated employee ID and fields for full name, position, and department. Confirm the exact fields in the source code before extending this documentation.

## Getting Started

1. Clone or download this repository.
2. Open the project folder in **Android Studio**.
3. Allow Gradle to sync and download the dependencies defined by the project.
4. Select an Android emulator or connected Android device compatible with the project's SDK configuration.
5. Run the app from Android Studio.

> **Note:** The minimum Android SDK version and exact build requirements should be checked in the project's Gradle configuration.

## How to Use

1. Launch the application.
2. Enter the employee details in the available input fields.
3. Use the add action to save an employee record.
4. View saved employees in the list.
5. Use the delete action beside an employee to remove that record.

## Screenshots

Add screenshots of the completed application here to demonstrate the employee list, adding an employee, and deleting a record. Store them in a `screenshots/` folder and link them from this section.

## Project Background

This project was developed for the practical component of STADIO's **MADB372 Mobile Application Development B** assessment. The brief called for an employee management application built with Kotlin, Jetpack Compose, Room Database, a repository layer, and ViewModel-based state management.

## Author

**Romeo Grant Fember**

## Documentation Note

This README is based on the academic project specification. The final source code and screenshots were not available for verification when it was written. Review the feature list, implementation details, and usage steps against the completed application before publishing.
