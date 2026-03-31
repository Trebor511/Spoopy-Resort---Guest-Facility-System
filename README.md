# Spoopy Resort – Guest Facility System (C++ / Unreal Engine)

## Overview
This repository is a focused gameplay systems sample extracted from a larger Unreal Engine project. It highlights how AI-driven guests evaluate needs, select facilities, reserve interaction slots, and safely move through interaction and exit states during a nightly resort simulation.

The goal of this sample is to showcase **C++ gameplay systems design**, **AI state management**, and **defensive programming** in a way that is easy for reviewers to read.

---

## Repository Structure

```text
spoopy-guest-facility-system/
├─ README.md
├─ .gitignore
├─ Source/
│  ├─ BaseFacility.h
│  ├─ BaseFacility.cpp
│  ├─ GuestAICharacter.h
│  ├─ GuestAICharacter.cpp
│  ├─ GuestSpawner.h
│  ├─ GuestSpawner.cpp
│  ├─ GuestAIController.h
│  ├─ GuestAIController.cpp
│  ├─ BTTask_FindFacilityEQS.h
│  ├─ BTTask_FindFacilityEQS.cpp
│  ├─ BTTask_ReserveFacilitySlot.h
│  ├─ BTTask_ReserveFacilitySlot.cpp
│  ├─ BTTask_Interact.h
│  └─ BTTask_Interact.cpp
└─ docs/
   ├─ system-overview.md
   └─ sample-notes.md
```

---

## What This Sample Shows
- Guest need system (**Hunger, Social, Fun**)
- Time-based need decay with pause and difficulty scaling
- Facility slot reservation and occupancy tracking
- Need-driven facility selection using **EQS**
- Blackboard-driven AI state flow
- Reserved-slot interaction and cleanup logic
- Night lifecycle management through a guest spawner

---

## Key Highlights

### Facility Slot System
Facilities track both **reserved** and **occupied** guests separately. This helps prevent multiple AI agents from selecting the same slot while still allowing orderly movement and service flow.

### Need-Based AI
Guests evaluate their lowest need and search for the best available facility to satisfy it.

### Reserved Interaction Flow
Guests reserve a slot, move to it, begin use, and complete or fail interaction with explicit cleanup. This was designed to reduce stuck states and make debugging easier.

### Night Flow Management
A central spawner controls guest arrival, end-of-night recall, and failure conditions when a guest reaches zero need.

---

## Suggested Review Path
If you are reviewing this sample for the first time, this is the best order:

1. `BaseFacility.h`
2. `GuestAICharacter.h` / `GuestAICharacter.cpp`
3. `BTTask_ReserveFacilitySlot.cpp`
4. `BTTask_Interact.cpp`
5. `BTTask_FindFacilityEQS.cpp`
6. `GuestSpawner.cpp`
7. `GuestAIController.cpp`

---

## Notes
This repository is intentionally trimmed down to keep the focus on core gameplay systems. Project-specific assets, Blueprints, and unrelated code have been omitted.

## Author
**Robert Poore**  
B.S. in Game Development – Full Sail University  
Gameplay / Systems Programmer
