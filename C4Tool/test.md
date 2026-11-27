
```mermaid
C4Context
title My Architecture

Person(person, "Person", "")
System(softwareSystem, "SoftwareSystem1", "")
System(softwareSystem, "SoftwareSystem2", "")
Rel(softwareSystem, person, "Uses")
Rel(softwareSystem, softwareSystem, "Uses")
```