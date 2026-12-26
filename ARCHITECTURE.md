# LearnPath architecture

```text
LearnPath
  Phase
    Module repository
      Lesson
        Practical lab
          .NET implementation
          Python implementation
```

The master repository owns curriculum, contracts, and the language-tab specification.

Each module repository owns its lessons, labs, tests, and sample data.

The learning UI renders graphical tabs. Markdown remains the cloneable source of truth.

```mermaid
flowchart LR
  Learner --> Viewer[Language-tab viewer]
  Viewer --> Lesson[Lesson markdown]
  Viewer --> DotNet[labs/.../dotnet]
  Viewer --> Python[labs/.../python]
  DotNet --> Tests[xUnit]
  Python --> PyTests[pytest]
```
