# Car Dealership System

A Java Swing record manager for a car dealership, built around the JDK `LinkedList`: insert, delete, search and count car records through dialogs.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue)
![Data structure](https://img.shields.io/badge/data%20structure-LinkedList-informational)
![Status](https://img.shields.io/badge/status-academic%20project-lightgrey)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/Car-Dealership-System)

> **Academic project.** University coursework (course code `CCC2113` appears in the app's window titles) on linked lists and the Java Collections Framework. `System Documentation.docx` contains the original write-up.

## The assignment

Create a `Car` class, then a `CarList` class that wraps a JCF `LinkedList` and exposes the operations needed to manage records, plus a separate client class with `main` that prompts the user and calls `CarList`.

## Features

- Login dialog with a 3-attempt limit before the program exits
- **Add** a car at the first position, the last position, or a chosen index
- **Remove** the first car, the last car, the car at an index, or all cars
- **Search** by index, or check whether an exact car-details record exists
- **Count** records and check for an empty list
- **Show all** records with their index
- Dialog-based error handling for bad indexes and empty lists

A car record holds: register number, model, colour, engine size (cc) and year of manufacture.

## Architecture

```mermaid
classDiagram
    class client {
        +main(args)
        +login()
        +AddCar()
        +RemoveCar()
        +SearchCar()
        +CheckCar()
        +ShowCar()
    }
    class CarList {
        -LinkedList~String~ carDatabase
        +addAtFirst(data)
        +addAtLast(data)
        +addAtCertainLocation(data, index)
        +removeAtFirst()
        +removeAtLast()
        +RemoveAtCertainLocation(index)
        +searchCar(index)
        +searchCarData(data)
        +checkIsEmpty()
        +getSize()
        +showAll()
    }
    class Car {
        -String registerNo
        -String model
        -String color
        -Double cc
        -int yearManufactured
        +CarDetails() String
    }
    client --> CarList : uses
    client --> Car : creates
    Car ..> CarList : formatted details stored as text
```

The client builds a `Car`, converts it to its `CarDetails()` text and stores that text in the `LinkedList<String>`. Search by data therefore matches the full details string exactly.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Java (default package, no build tool) |
| Data structure | `java.util.LinkedList` (Java Collections Framework) |
| GUI | Java Swing `JOptionPane` dialogs |

## Project structure

```text
Car-Dealership-System/
├── client.java                 # entry point: login, menus, input handling
├── CarList.java                # LinkedList operations
├── Car.java                    # car data class
└── System Documentation.docx   # assignment write-up
```

## Getting started

Prerequisite: a JDK. The project compiles cleanly with OpenJDK 27.

```bash
git clone https://github.com/Syf-Almjd/Car-Dealership-System.git
cd Car-Dealership-System
mkdir -p out
javac -d out *.java
java -cp out client
```

The login credentials are hard-coded in `client.java` (a coursework placeholder, not real authentication). Run the program from a desktop session, since it uses Swing dialogs.

## Status and limitations

Archived coursework. Records are stored as formatted strings rather than `Car` objects, so edits would require rebuilding the text; there is no persistence and no test suite. The compile step was verified; the GUI flow was not exercised here.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
