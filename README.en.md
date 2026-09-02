# Dungeon Generator Tutorial Index

This directory collects beginner-oriented walkthroughs and per-asset/class reference pages for the plugin.
If you are new to the plugin, new to Unreal Engine, or not mainly an engineer, start with the "Read First" section in order.

If you want to build the visuals with your own meshes, reading the **mesh preparation page** right after `QuickStart` is usually the easiest path.

## Basic Data Relationships
The diagram below shows the minimum assets you usually create first, and where they are assigned.

```mermaid
graph TD;
    Level["Level"] --> GenerateActor["ADungeonGenerateActor"]
    GenerateActor --> Parameter["Generate parameter<br/>UDungeonGenerateParameter"]
    Parameter --> RoomMeshDb["Room Mesh Set Database"]
    Parameter --> AisleMeshDb["Aisle Mesh Set Database"]
    Parameter --> InteriorDb["Interior Database<br/>optional"]
    Parameter --> SensorDb["Gameplay Room Sensor<br/>optional"]
    Parameter --> SubLevelDb["SubLevel Database<br/>optional"]
    RoomMeshDb --> RoomVisuals["Room floors, walls, roofs, chandeliers"]
    AisleMeshDb --> AisleVisuals["Aisle floors, walls, roofs"]
    InteriorDb --> Decoration["Furniture, decoration, vegetation"]
    SensorDb --> Gameplay["Room-entry gameplay events"]
    SubLevelDb --> SpecialRooms["Hand-authored start, goal, or special rooms"]
```

## Read First
1. [Dungeon Generator Quick Start](QuickStart.en)
   The shortest path to generating and previewing one dungeon.
2. [ADungeonGenerateActor Guide](ADungeonGenerateActor.en)
   The runtime actor you place in a level, including its role and main settings.
3. [UDungeonGenerateParameter Guide](UDungeonGenerateParameter.en)
   The central asset that controls layout, start position, and database references.

## Improve Visuals
- [Prepare Mesh Parts](PrepareMeshParts.en)
  The starting point for using your own meshes. It explains the required floor, wall, and roof setup, when a slope is needed, and the correct orientation and pivot.
- [Using the StaticMesh Fit Tool](StaticMeshFitTool.en)
  Check selected Static Mesh assets against the Dungeon Generator grid and generate fitted copies.
- [UDungeonMeshSetDatabase Guide](UDungeonMeshSetDatabase.en)
  Manage visual themes such as floors, walls, roofs, and chandeliers.
- [FDungeonMeshParts Reference](FDungeonMeshParts.en)
  How to register a single mesh part.
- [FDungeonRandomActorParts Reference](FDungeonRandomActorParts.en)
  Probability-based actor parts.
- [FDungeonDoorActorParts Reference](FDungeonDoorActorParts.en)
  Actor parts for doors.

## Add Special Rooms and Events
- [ADungeonSubLevelScriptActor Guide](ADungeonSubLevelScriptActor.en)
  Parent class for hand-authored special-room sublevels.
- [UDungeonSubLevelDatabase Guide](UDungeonSubLevelDatabase.en)
  Register start rooms, goal rooms, and random special rooms.
- [ADungeonRoomSensorBase Guide](ADungeonRoomSensorBase.en)
  Base class for room-entry events, traps, and BGM switching.
  Decide which sensor class is used in which room.
- [UDungeonInteriorDatabase Guide](UDungeonInteriorDatabase.en)
  Spawn furniture, decorations, and vegetation by tag.

## Advanced
- [Runtime Load Reduction](LoadReduction.en)
  Keep large runtime dungeons comfortable by using `ADungeonMainLevelScriptActor` and `UDungeonComponentActivatorComponent` to reduce work for far-away actors, lights, AI, collision, and Tick.
- [Generate Minimap Textures](GenerateMinimapTexture.en)
  Generate minimaps from the dungeon and use them for saved textures or widget display.
- [Apply MissionGraph](ApplyMissionGraph.en)
  Build a progression route with locked doors and key placement using MissionGraph.
- [Custom Selector Guide](CustomSelector.en)
  Replace mesh-set or part selection rules with built-in or Blueprint selector objects.
- [Lobby Connection Guide](LobbyConnection.en)
  Connect a prebuilt lobby or a hand-authored start-room sublevel to the dungeon.

## Minimum Required Assets
- `Generate parameter` asset
- Two `Mesh set database` assets
  One is usually for rooms and the other for aisles.
- A level for previewing the result
  You can either preview from `Window > DungeonGenerator` or place `ADungeonGenerateActor` in a level.

## Common Blockers
- The room or aisle `Mesh set database` is not assigned
- The `Mesh set database` contains no floor, wall, or roof mesh
- The sublevel `GridSize` does not match `Theme.HorizontalGridSize` / `Theme.VerticalGridSize` in `UDungeonGenerateParameter`
- You edited `UDungeonSubLevelDatabase` or `UDungeonInteriorDatabase` but forgot to run `Build`

## Read Next
- [Dungeon Generator Quick Start](QuickStart.en)
  Start here if you want the fastest path to a working dungeon.
- [Prepare Mesh Parts](PrepareMeshParts.en)
  Read this next if you want to start building your own floor, wall, roof, and slope meshes.
- [Using the StaticMesh Fit Tool](StaticMeshFitTool.en)
  Read this next if you want to check existing Static Mesh sizes or generate grid-fitted copies.
- [ADungeonGenerateActor Guide](ADungeonGenerateActor.en)
  Read this next if you want to generate dungeons in-game from a level.
- [Runtime Load Reduction](LoadReduction.en)
  Read this next if your runtime dungeon contains many enemies, lights, decorations, or collision-heavy actors.
- [UDungeonGenerateParameter Guide](UDungeonGenerateParameter.en)
  Read this next if you want a full overview of the main generation settings.

