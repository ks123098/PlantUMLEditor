# PlantUML Editor

A Windows desktop application for creating, editing, and previewing UML diagrams using the [PlantUML](https://plantuml.com/) language — built with C# and WPF on .NET 8.

![Platform](https://img.shields.io/badge/platform-Windows-blue?logo=windows)
![Framework](https://img.shields.io/badge/.NET-8.0-purple?logo=dotnet)
![PlantUML](https://img.shields.io/badge/PlantUML-v1.2024.1-brightgreen)
![Languages](https://img.shields.io/badge/languages-13-orange)

---

## Features

- **Live diagram editor** — Write PlantUML syntax and instantly preview rendered diagrams
- **16 built-in templates** — Ready-to-use examples for Class, Sequence, Use Case, and Activity diagrams
- **Export support** — Save diagrams as PNG, SVG, and more
- **Custom styling** — Apply skinparam themes, colors, and layout hints
- **13 UI languages** — Czech, German, Spanish, French, Italian, Japanese, Korean, Polish, Portuguese (BR), Russian, Turkish, Chinese (Simplified & Traditional)
- **Embedded PlantUML engine** — No internet connection required; renders locally via bundled `plantuml.jar`

---

## Requirements

| Requirement | Version |
|-------------|---------|
| OS | Windows 10 / 11 (64-bit) |
| .NET Runtime | .NET 8.0 Desktop Runtime |
| Java | JRE 8+ (required by PlantUML engine) |

> **Note:** The application is self-contained for .NET dependencies. However, Java must be installed for PlantUML rendering to work.

---

## Getting Started

1. **Download** the latest release from the [Releases](../../releases) page
2. **Extract** the zip archive to a folder of your choice
3. **Run** `PlantUMLEditor.exe`
4. Pick a template from the **Templates** menu or start writing PlantUML code directly

### Quick Example

```plantuml
@startuml
class Person {
    - name: string
    - age: int
    + greet(): string
}

class Employee extends Person {
    - department: string
    + work(): void
}

Person <|-- Employee
@enduml
```

---

## Templates

The `Templates/` folder contains 16 pre-built diagrams to get you started:

| Template | Description |
|----------|-------------|
| `ClassDiagram.puml` | Full class hierarchy with relationships |
| `SequenceDiagram.puml` | Interaction flows between components |
| `UseCaseDiagram.puml` | Actor and use case relationships |
| `ActivityDiagram.puml` | Process flows with decision nodes |
| `RobotSystemUseCase.puml` | Real-world robot management system example |
| `Ashrafi_ClassDiagram.puml` | E-commerce domain class diagram |
| `PatientExample.puml` | Hospital patient management diagram |
| `style.puml` | Reusable style/theme definitions |
| `LAYOUT_GUIDE.md` | Tips for controlling diagram layout direction |
| ...and more | |

---

## Project Structure

```
PlantUMLEditor/
├── PlantUMLEditor.exe          # Main application
├── PlantUMLEditor.dll          # Core application library
├── PlantUMLEditor.runtimeconfig.json
├── Resources/
│   └── plantuml.jar            # Embedded PlantUML engine (v1.2024.1)
├── Templates/                  # 16 diagram templates
│   ├── ClassDiagram.puml
│   ├── SequenceDiagram.puml
│   └── ...
└── Simplified Class Box Icon.png
```

---

## Tech Stack

- **Language:** C#
- **UI Framework:** WPF (Windows Presentation Foundation)
- **Target Framework:** .NET 8.0
- **Diagram Engine:** [PlantUML](https://plantuml.com/) v1.2024.1 (Java)
- **Platform:** Windows x64

---

## License

This project is provided as-is. See [LICENSE](LICENSE) for details.
