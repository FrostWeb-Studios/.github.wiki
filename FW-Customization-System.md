# FW Customization System

Data-driven character customization with race/gender presets, DMI texture swapping, unlock tracking, and compact replication for Unreal Engine 5.

## Status: Near Ready

## Overview

FWCustomizationSystem provides a complete character appearance system with race and gender support, PBR texture-based skin tones, eye colors, hair styles/colors, and facial hair. It uses Dynamic Material Instances for runtime texture swapping, compact network replication (~8 bytes per profile), and a data-driven unlock system supporting achievements, quests, purchases, and premium content.

## Dependencies

| Module | Required |
|--------|----------|
| Core / CoreUObject / Engine | Yes |
| NetCore | Yes |

No external plugin dependencies — works with Core UE5 only.

## Installation

1. Copy the `FWCustomizationSystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWCustomizationSystem"` to your module's `Build.cs` dependencies

## Quick Start

```cpp
// Add component to your character
UFWCustomizationComponent* CustomComp = CreateDefaultSubobject<UFWCustomizationComponent>(TEXT("Customization"));

// Set race and gender
CustomComp->SetRace(EFWRace::Human);
CustomComp->SetGender(EFWGender::Female);

// Select appearance options by index
CustomComp->SetSlotSelection(EFWCustomizationSlot::SkinTone, 2);
CustomComp->SetSlotSelection(EFWCustomizationSlot::HairStyle, 5);
CustomComp->SetSlotSelection(EFWCustomizationSlot::HairColor, 3);

// Listen for changes (Blueprint mesh attachment)
CustomComp->OnHairStyleChanged.AddDynamic(this, &AMyCharacter::OnHairChanged);
CustomComp->OnFacialHairChanged.AddDynamic(this, &AMyCharacter::OnFacialHairChanged);

// Get DMIs for custom material work
UMaterialInstanceDynamic* BodyDMI = CustomComp->GetBodyDMI();
```

## Component

### UFWCustomizationComponent

Manages character customization profile, replication, DMI creation, and visual application.

**Networking:** Only `FFWCustomizationProfile` is replicated (~8 bytes). Clients resolve DataAssets locally from indices. Server validates indices before applying.

#### Profile Management

| Function | Description |
|----------|-------------|
| `SetProfile(NewProfile)` | Set entire customization profile (sends server RPC on clients) |
| `SetSlotSelection(Slot, Index)` | Set a single slot by index |
| `GetProfile()` | Get current profile |
| `GetSlotSelection(Slot)` | Get current index for a slot |
| `SetRace(NewRace)` | Set race (resets all indices) |
| `SetGender(NewGender)` | Set gender |
| `GetRace()` | Get current race |
| `GetGender()` | Get current gender |
| `RefreshVisuals()` | Force full visual refresh |

#### Option Accessors

| Function | Returns | Description |
|----------|---------|-------------|
| `GetCurrentSkinToneOption()` | `UFWSkinToneOption*` | Currently selected skin tone |
| `GetCurrentEyeColorOption()` | `UFWEyeColorOption*` | Currently selected eye color |
| `GetCurrentHairStyleOption()` | `UFWHairStyleOption*` | Currently selected hair style |
| `GetCurrentHairColorOption()` | `UFWHairColorOption*` | Currently selected hair color |
| `GetCurrentFacialHairOption()` | `UFWFacialHairOption*` | Currently selected facial hair |
| `GetHairMesh()` | `TSoftObjectPtr<USkeletalMesh>` | Hair mesh for Blueprint attachment |
| `GetFacialHairMesh()` | `TSoftObjectPtr<USkeletalMesh>` | Facial hair mesh for Blueprint attachment |

#### DMI Access

| Function | Returns | Description |
|----------|---------|-------------|
| `GetBodyDMI()` | `UMaterialInstanceDynamic*` | Body material (skin textures) |
| `GetHairDMI()` | `UMaterialInstanceDynamic*` | Hair material |
| `GetEyeDMI()` | `UMaterialInstanceDynamic*` | Eye material |
| `GetFacialHairDMI()` | `UMaterialInstanceDynamic*` | Facial hair material |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnSlotChanged` | `Slot, Profile` | Any customization slot changed |
| `OnProfileApplied` | `Profile` | Full visual refresh completed |
| `OnHairStyleChanged` | `HairStyleOption*` | Hair style changed (use for mesh attachment in BP) |
| `OnFacialHairChanged` | `FacialHairOption*` | Facial hair changed (use for mesh attachment in BP) |

## Subsystem

### UFWCustomizationUnlockSubsystem

GameInstance subsystem that tracks which customization options and races are unlocked.

#### Unlock Checks

| Function | Returns | Description |
|----------|---------|-------------|
| `IsOptionUnlocked(OptionId)` | `bool` | Check if option is unlocked |
| `CanUnlockOption(Option, OutReason)` | `bool` | Check if option can be unlocked |
| `IsRaceUnlocked(Race)` | `bool` | Check if race is unlocked (Human always unlocked) |
| `GetUnlockedOptionsForSlot(Database, Slot, Race, Gender)` | `TArray<FName>` | All unlocked options for a slot |

#### Unlocking

| Function | Description |
|----------|-------------|
| `UnlockOption(OptionId)` | Grant unlock for a specific option |
| `UnlockRace(Race)` | Grant unlock for a race |
| `TryPurchaseUnlock(Option, OutReason)` | Attempt currency-based unlock |

#### Integration Hooks

| Function | Description |
|----------|-------------|
| `OnAchievementEarned(AchievementId)` | Check for and grant associated unlocks |
| `OnQuestCompleted(QuestId)` | Check for and grant associated unlocks |

#### Persistence

| Function | Description |
|----------|-------------|
| `GetSaveData()` | Get current unlock data for saving |
| `LoadSaveData(SaveData)` | Load unlock data from save |
| `ResetToDefaults()` | Reset all unlocks to defaults |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnCustomizationUnlocked` | `Slot, OptionId` | Option unlocked |
| `OnRaceUnlocked` | `Race` | Race unlocked |

## Data Assets

### UFWCustomizationDatabase

Central database containing all race configurations. Main entry point for accessing customization data.

| Function | Description |
|----------|-------------|
| `GetRaceConfig(Race)` | Get configuration for a race |
| `GetAvailableRaces()` | All races with valid configurations |
| `HasRaceConfig(Race)` | Check if race has configuration |

### UFWRaceConfig

Configuration for a single race with all available options per slot.

| Property | Type | Description |
|----------|------|-------------|
| `Race` | `EFWRace` | Which race this configures |
| `SkinTones` | `TArray<UFWSkinToneOption*>` | Available skin tones |
| `EyeColors` | `TArray<UFWEyeColorOption*>` | Available eye colors |
| `HairStyles` | `TArray<UFWHairStyleOption*>` | Available hair styles |
| `HairColors` | `TArray<UFWHairColorOption*>` | Available hair colors |
| `FacialHairOptions` | `TArray<UFWFacialHairOption*>` | Available facial hair |

| Function | Description |
|----------|-------------|
| `GetOptionCountForSlot(Slot, Gender)` | Count options for a slot, filtered by gender |
| `IsValidIndex(Slot, Index)` | Check if index is valid |
| `ClampIndex(Slot, Index)` | Clamp index to valid range |

### Option Data Assets

All options extend `UFWCustomizationOptionBase` which provides:
- `OptionId` — Unique identifier
- `DisplayName` / `Description` / `Thumbnail` — UI data
- `UnlockRequirement` — Unlock conditions
- `AvailableRaces` / `AvailableGenders` — Filtering (empty = all)

| Asset | Slot | Key Properties |
|-------|------|---------------|
| `UFWSkinToneOption` | SkinTone | PBR texture set (SkinDiffuse, SkinNormal, SkinMR) |
| `UFWEyeColorOption` | EyeColor | Eye textures + `IrisColor` tint + `PupilScale` |
| `UFWHairStyleOption` | HairStyle | `HairMesh` (SkeletalMesh) + `AttachSocket` + `bIsNoHairOption` |
| `UFWHairColorOption` | HairColor | `PrimaryColor`, `SecondaryColor`, `RootColor` (FLinearColor) |
| `UFWFacialHairOption` | FacialHair | `FacialHairMesh` + `AttachSocket` + `bIsNoFacialHairOption` |

## Core Types

### EFWRace

`Human`, `Dwarf`, `Orc`

### EFWGender

`Male`, `Female`

### EFWCustomizationSlot

`SkinTone`, `EyeColor`, `HairStyle`, `HairColor`, `FacialHair`, `Face` (reserved), `Tattoo` (reserved), `Scar` (reserved)

### EFWUnlockType

`Default`, `Achievement`, `Quest`, `Level`, `SkillLevel`, `Purchase`, `Premium`, `Event`

### FFWCustomizationProfile

Compact profile struct (~8 bytes) for efficient replication.

| Field | Type | Description |
|-------|------|-------------|
| `Race` | `EFWRace` | Selected race |
| `Gender` | `EFWGender` | Selected gender |
| `SkinToneIndex` | `uint8` | Index into race's skin tones |
| `EyeColorIndex` | `uint8` | Index into race's eye colors |
| `HairStyleIndex` | `uint8` | Index into race's hair styles |
| `HairColorIndex` | `uint8` | Index into race's hair colors |
| `FacialHairIndex` | `uint8` | Index into race's facial hair (0 = none) |
| `FaceIndex` | `uint8` | Index into race's faces |

### FFWCustomizationTextureSet

PBR texture set for material-based customization.

| Field | Type | Description |
|-------|------|-------------|
| `Diffuse` | `TSoftObjectPtr<UTexture2D>` | Base color/albedo |
| `Normal` | `TSoftObjectPtr<UTexture2D>` | Normal map |
| `MetallicRoughness` | `TSoftObjectPtr<UTexture2D>` | Packed metallic/roughness |
| `Mask` | `TSoftObjectPtr<UTexture2D>` | Mask/alpha/blending |

### FFWUnlockRequirement

| Field | Type | Description |
|-------|------|-------------|
| `UnlockType` | `EFWUnlockType` | Type of requirement |
| `UnlockReferenceId` | `FName` | Reference ID (achievement, quest, etc.) |
| `RequiredValue` | `int32` | Required level/currency amount |

## Architecture

```
Data Layer                    Runtime Layer              Network
──────────                    ─────────────              ───────
UFWCustomizationDatabase      UFWCustomizationComponent  FFWCustomizationProfile
├── UFWRaceConfig (Human)     ├── Profile Management     (~8 bytes replicated)
│   ├── SkinTones[]           ├── DMI Creation
│   ├── EyeColors[]           ├── Texture Application    Server RPC
│   ├── HairStyles[]          └── Event Broadcasting     (SetProfile)
│   ├── HairColors[]
│   └── FacialHair[]          UFWCustomizationUnlock     FFWCustomizationUnlock
├── UFWRaceConfig (Dwarf)     Subsystem                  SaveData
└── UFWRaceConfig (Orc)       ├── Unlock Tracking        (Persistence)
                              ├── Requirement Eval
                              └── Save/Load
```

### Key Design Patterns

- **Compact replication** — Only indices replicated, DataAssets resolved locally
- **DMI texture swapping** — C++ handles material parameters, Blueprint handles mesh attachment
- **Data-driven options** — All appearance options are DataAssets, no code changes needed
- **Race/gender filtering** — Options can be restricted to specific races and genders
- **Flexible unlock system** — Supports 8 unlock types with integration hooks

## Source Files

| File | Description |
|------|-------------|
| `FWCustomizationTypes.h` | Enums, structs (profile, textures, unlocks) |
| `FWCustomizationOptionBase.h/cpp` | Abstract option base class |
| `FWTextureCustomizationOption.h` | Texture-based option base |
| `FWSkinToneOption.h` | Skin tone data asset |
| `FWEyeColorOption.h` | Eye color data asset |
| `FWHairStyleOption.h` | Hair style data asset |
| `FWHairColorOption.h` | Hair color data asset |
| `FWFacialHairOption.h` | Facial hair data asset |
| `FWRaceConfig.h/cpp` | Per-race configuration data asset |
| `FWCustomizationDatabase.h/cpp` | Central database data asset |
| `FWCustomizationComponent.h/cpp` | Runtime component |
| `FWCustomizationUnlockSubsystem.h/cpp` | Unlock tracking subsystem |
| `FWCustomizationSystemModule.h/cpp` | Module implementation |
