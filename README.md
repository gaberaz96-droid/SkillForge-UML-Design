[README (5).md](https://github.com/user-attachments/files/35572442/README.5.md)
# SkillForge-UML-Design
# SkillForge – UML Design

This repository contains the UML and workflow design documentation for **SkillForge**, a desktop Learning Management System (LMS). It is the design/documentation companion to the SkillForge application repository.

## Purpose

The diagrams describe the planned and documented structure of the LMS, its main user roles, and the interactions involved in common learning workflows. They are intended to support requirements analysis, object-oriented design, implementation, and project presentation.

## System scope

SkillForge is organized around three main actors:

- **Student** – browses available courses, enrolls, accesses lessons, completes quizzes, tracks learning progress, and receives course certificates.
- **Instructor** – creates and manages courses, lessons, and quiz content, and reviews learning analytics.
- **Administrator** – manages users and reviews course submissions, including approval or rejection.

The design also includes core entities and services for users, courses, lessons, quizzes, certificates, statistics, and persistence.

## Diagrams included

| File | Diagram / purpose |
|---|---|
| `UseCase.drawio` | Use-case view of the actors and their interactions with the LMS. |
| `EnrollCourseActivity.drawio` | Activity workflow for course enrollment. |
| `Sequence Diagram.drawio` | Sequence-oriented interaction documentation. |
| `finalversionof class.drawio.png` | Exported image of a class diagram. |
| `Untitled Diagram.drawio` | Additional editable design diagram. |
| `Untitled Diagram` | Additional diagram/source artifact. |

The repository may include alternate or intermediate diagram versions. Review the diagrams and select the intended final version when presenting the design.

## Main design concepts

### User roles

The model distinguishes `Student`, `Instructor`, and `Admin` as specialized user roles. Shared user identity information is represented by a base `User` concept.

### Course and lesson structure

A `Course` groups lessons and maintains course metadata, instructor ownership, enrollment information, and approval status. A `Lesson` contains learning content and can be associated with a quiz.

### Assessment

`Quiz` groups questions. `Question` stores the question text, answer choices, and correct choice. Quiz attempts and scores contribute to student learning records.

### Progress and certificates

Student progress is tracked across course lessons. Completion information can be used to determine certificate eligibility. The design includes certificate records linked to a student and a course.

### Services and data management

The design depicts service/manager components responsible for user operations, course operations, quiz operations, analytics, and data persistence. The JSON database manager represents the persistence layer in the documented design.

## Open and edit the diagrams

The `.drawio` files can be opened with:

- [diagrams.net](https://app.diagrams.net/)
- The diagrams.net desktop application

To edit a diagram:

1. Open diagrams.net.
2. Select **File → Open From → Device**.
3. Choose the required `.drawio` file.
4. Edit the diagram.
5. Save the file in `.drawio` format to preserve editability.

To include a diagram in a report, export it as PNG, SVG, or PDF from diagrams.net.

## Repository structure

```text
SkillForge-UML-Design/
├── EnrollCourseActivity.drawio
├── Sequence Diagram.drawio
├── Untitled Diagram
├── Untitled Diagram.drawio
├── UseCase.drawio
├── finalversionof class.drawio.png
└── README.md
```

## Relationship to the SkillForge application

This repository documents the design of SkillForge. The Java implementation, Swing screens, backend classes, and JSON data files are maintained separately in the SkillForge application repository.

The diagrams are design artifacts; a diagram should not be interpreted as proof that every depicted operation is implemented in the application. Refer to the application source code for implementation status.

## Suggested presentation order

For a project report or demonstration, the following order is recommended:

1. Use Case Diagram – introduces actors and system capabilities.
2. Class Diagram – explains the static object model and relationships.
3. Sequence Diagram – explains interactions between screens, services, and data components.
4. Enrollment Activity Diagram – explains the decision flow for joining a course.

## Future documentation improvements

- Rename intermediate diagram files to descriptive, versioned names.
- Add a single clearly identified final class diagram.
- Add diagram captions and a short explanation of each workflow.
- Keep the design synchronized with changes to the Java implementation.
- Export presentation-ready SVG or PDF versions.

## License

No license file is included. Add a license if you intend to distribute the diagrams for reuse.

## Author

SkillForge system design documentation. Add contributor names and links here.
