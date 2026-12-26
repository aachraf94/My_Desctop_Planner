# My Desktop Planner

![Java 19](https://img.shields.io/badge/Java%2019-ED8B00?logo=openjdk&logoColor=white)
![JavaFX 19](https://img.shields.io/badge/JavaFX%2019-1B6AC6)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A desktop application for organizing your time, built with **Java** and **JavaFX**.

## Overview

My Desktop Planner lets each user create a personal planning over a period of time, define their free time slots, and schedule their tasks into them, either manually or automatically.

## Features

- **User accounts**: sign up and log in with a username and password.
- **Plannings**: create a planning with a start date, an end date, and a minimum slot duration.
- **Time slots**: define free slots (*créneaux libres*). When a task is scheduled, the slot becomes occupied, and any time left over is kept as a new free slot.
- **Tasks**: create simple or decomposable tasks with:
  - a duration and a deadline
  - a priority (`LOW`, `MEDIUM`, `HIGH`)
  - a category (studies, work, hobby, sport, health, other) and a color
  - a status (not realized, in progress, completed, delayed, cancelled)
- **Scheduling**: place a task into a free slot yourself, or let the app plan unscheduled tasks automatically by priority.
- **Projects**: group related tasks together.
- **Calendar view**: see the tasks scheduled on each day.
- **Persistence**: all data is saved locally through Java serialization.

## Tech Stack

- **Language:** Java 19
- **UI:** JavaFX 19 (controls + FXML)
- **Build tool:** Maven (with the JavaFX Maven plugin)
- **Testing:** JUnit 5
- **Persistence:** Java object serialization

## Project Structure

The project follows the MVC pattern:

```
src/main/java/com/example/my_desktop_planner/
├── HelloApplication.java   # Entry point: loads data and starts the UI
├── Models/                 # Domain classes (Utilisateur, Planning, Tache, Creneau, Projet...)
└── Controllers/            # JavaFX controllers for each screen

src/main/resources/com/example/my_desktop_planner/
├── Views/                  # FXML screens (login, sign-up, calendar, add task...)
├── images/                 # Icons and images
└── datafile/               # Saved application data (myDesktopPlanner.dat)
```

## Requirements

- JDK 19
- Maven (or use the included Maven wrapper)

## Running the App

From the project root:

```bash
./mvnw clean javafx:run
```

On Windows:

```bash
mvnw.cmd clean javafx:run
```

## Authors

- Abdelkebir Achraf
- Chamel Nadir Bouacha

## License

[MIT](LICENSE)
