# FW Dialogue System

Data-driven dialogue trees with conditions, actions, and cross-plugin integration for Unreal Engine 5.

## Status: Near Ready

## Overview

FWDialogueSystem provides a node-based dialogue tree system stored as DataAssets. It supports branching conversations with player choices, condition-gated responses, executable actions on node entry or response selection, and full network replication. Optionally integrates with FWSkillSystem (skill-level conditions), FWInventorySystem (item conditions/rewards), and FWQuestSystem (quest state conditions/actions).

## Dependencies

| Module | Required |
|--------|----------|
| GameplayTags | Yes |
| NetCore | Yes |
| FWSkillSystem | Optional (compile-time) |
| FWInventorySystem | Optional (compile-time) |
| FWQuestSystem | Optional (compile-time) |

Optional dependencies are auto-detected at build time via `WITH_FWSKILLSYSTEM`, `WITH_FWINVENTORYSYSTEM`, `WITH_FWQUESTSYSTEM` defines.

## Installation

1. Copy the `FWDialogueSystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWDialogueSystem"` to your module's `Build.cs` dependencies

## Quick Start

```cpp
// 1. Create a UFWDialogueTree DataAsset in the editor
// 2. Add nodes with NPC text and player responses
// 3. Add conditions to responses and actions to nodes

// Add component to your NPC actor
UFWDialogueComponent* DialogueComp = CreateDefaultSubobject<UFWDialogueComponent>(TEXT("Dialogue"));
DialogueComp->DialogueTree = MyDialogueTreeAsset;

// Start dialogue when player interacts
DialogueComp->StartDialogue(PlayerActor);

// Listen for events
DialogueComp->OnDialogueStarted.AddDynamic(this, &AMyNPC::OnDialogueStarted);
DialogueComp->OnNodeChanged.AddDynamic(this, &AMyNPC::OnNodeChanged);

// Get available responses (auto-filtered by conditions)
TArray<FFWDialogueResponse> Responses = DialogueComp->GetAvailableResponses();

// Player selects a response
DialogueComp->SelectResponse(ResponseIndex);
```

## Component

### UFWDialogueComponent

Placed on NPCs to enable dialogue conversations. Manages state, filters responses by conditions, executes actions, and replicates across the network.

#### Functions

| Function | Returns | Description |
|----------|---------|-------------|
| `StartDialogue(Interactor)` | `bool` | Begin dialogue with an actor |
| `SelectResponse(ResponseIndex)` | `bool` | Select a response by index |
| `EndDialogue()` | - | End current dialogue |
| `GetCurrentNode(OutNode)` | `bool` | Get current node data |
| `GetAvailableResponses()` | `TArray<FFWDialogueResponse>` | Responses filtered by conditions |
| `IsDialogueActive()` | `bool` | Check if dialogue is active |
| `GetCurrentInteractor()` | `AActor*` | Get conversation partner |

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `DialogueTree` | `UFWDialogueTree*` | The dialogue tree asset |
| `CurrentNodeId` | `FName` | Current node (replicated) |
| `CurrentInteractor` | `AActor*` | Current conversation partner (replicated) |
| `bIsDialogueActive` | `bool` | Whether dialogue is active (replicated) |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnDialogueStarted` | `Interactor, Tree` | Dialogue began |
| `OnDialogueEnded` | `Interactor` | Dialogue ended |
| `OnNodeChanged` | `NodeId, Node` | Current node changed |

## Data Assets

### UFWDialogueTree

PrimaryDataAsset defining a complete conversation.

| Property | Type | Description |
|----------|------|-------------|
| `TreeId` | `FName` | Unique tree identifier |
| `Nodes` | `TArray<FFWDialogueNode>` | All dialogue nodes |
| `StartNodeId` | `FName` | Starting node for the conversation |

| Function | Description |
|----------|-------------|
| `FindNode(NodeId, OutNode)` | Locate a node by ID |
| `GetStartNode(OutNode)` | Get the starting node |

## Core Types

### FFWDialogueNode

A single node in the dialogue tree (NPC speech).

| Field | Type | Description |
|-------|------|-------------|
| `NodeId` | `FName` | Unique identifier within the tree |
| `SpeakerName` | `FText` | NPC speaker name |
| `DialogueText` | `FText` | NPC dialogue text |
| `Responses` | `TArray<FFWDialogueResponse>` | Player response options |
| `EntryActions` | `TArray<UFWDialogueActionBase*>` | Actions executed when node is entered |

### FFWDialogueResponse

A single player response option.

| Field | Type | Description |
|-------|------|-------------|
| `ResponseText` | `FText` | Text shown to player |
| `NextNodeId` | `FName` | Target node ID (empty = end dialogue) |
| `Conditions` | `TArray<UFWDialogueConditionBase*>` | Conditions for this option to appear |
| `Actions` | `TArray<UFWDialogueActionBase*>` | Actions executed when selected |

## Actions

Actions execute when nodes are entered or responses are selected. All extend `UFWDialogueActionBase` (abstract, Blueprintable, instanced inline).

### Built-in Actions

| Action | Properties | Description |
|--------|-----------|-------------|
| `UFWDlgAction_GiveItem` | `ItemDefinitionId`, `Quantity` | Give item to player (requires FWInventorySystem) |
| `UFWDlgAction_GiveCurrency` | `Amount`, `CurrencyComponentClassPath` | Give currency to player |
| `UFWDlgAction_OpenVendor` | *(none)* | Open vendor UI on the dialogue owner |
| `UFWDlgAction_StartQuest` | `QuestId` | Start a quest (requires FWQuestSystem) |

### Custom Actions

Extend `UFWDialogueActionBase` in C++ or Blueprint and override `ExecuteAction(Interactor, DialogueOwner)`.

```cpp
UCLASS()
class UMyCustomAction : public UFWDialogueActionBase
{
    GENERATED_BODY()
    virtual void ExecuteAction_Implementation(AActor* Interactor, AActor* DialogueOwner) override
    {
        // Your custom logic
    }
};
```

## Conditions

Conditions determine if a response option is available. All extend `UFWDialogueConditionBase` (abstract, Blueprintable, instanced inline).

All conditions support `bNegate` to invert the result (NOT logic).

### Built-in Conditions

| Condition | Properties | Description |
|-----------|-----------|-------------|
| `UFWDlgCondition_HasItem` | `ItemDefinitionId`, `RequiredQuantity` | Player has minimum item quantity (FWInventorySystem) |
| `UFWDlgCondition_HasCurrency` | `RequiredAmount`, `CurrencyComponentClassPath` | Player has minimum currency |
| `UFWDlgCondition_QuestState` | `QuestId`, `RequiredState` | Quest is in a specific state (FWQuestSystem) |
| `UFWDlgCondition_SkillLevel` | `SkillType`, `RequiredLevel` | Player has minimum skill level (FWSkillSystem) |

### Custom Conditions

Extend `UFWDialogueConditionBase` and override `EvaluateCondition(Interactor)`.

## Currency Integration

The plugin supports flexible currency via component class path configuration:

- **Per-action/condition:** Set `CurrencyComponentClassPath` directly
- **Fallback:** `[/Script/FWDialogueSystem.FWDialogueSettings] CurrencyComponentClassPath` in DefaultGame.ini

**Expected interface:** UActorComponent subclass with:
- `void AddCurrency(int64 Amount)` — For giving currency
- `bool CanAfford(int64 Amount)` — For checking currency

## Architecture

```
UFWDialogueTree (DataAsset)
├── FFWDialogueNode[]
│   ├── SpeakerName + DialogueText
│   ├── EntryActions[] ──► Execute on node entry
│   └── FFWDialogueResponse[]
│       ├── ResponseText
│       ├── Conditions[] ──► Filter availability
│       ├── Actions[] ──► Execute on selection
│       └── NextNodeId ──► Navigate to next node
│
└── UFWDialogueComponent (on NPC)
    ├── StartDialogue() → NavigateToNode(StartNodeId)
    ├── GetAvailableResponses() → Filter by conditions
    ├── SelectResponse() → Execute actions → Navigate
    └── EndDialogue() → Clear state

Cross-Plugin Integration:
├── FWInventorySystem → GiveItem action, HasItem condition
├── FWQuestSystem → StartQuest action, QuestState condition
└── FWSkillSystem → SkillLevel condition
```

### Dialogue Flow

1. Player interacts with NPC → `StartDialogue(PlayerActor)`
2. Component navigates to `StartNodeId`, executes entry actions
3. `OnNodeChanged` fires → UI displays NPC text
4. `GetAvailableResponses()` returns condition-filtered options
5. Player selects response → response actions execute
6. Navigate to `NextNodeId` (empty = end dialogue)
7. Repeat from step 3

## Source Files

| File | Description |
|------|-------------|
| `FWDialogueTypes.h` | Core structs (FFWDialogueNode, FFWDialogueResponse) |
| `FWDialogueTree.h/cpp` | Dialogue tree data asset |
| `FWDialogueComponent.h/cpp` | NPC dialogue component |
| `FWDialogueActionBase.h` | Abstract action base class |
| `FWDlgAction_GiveItem.h/cpp` | Give item action |
| `FWDlgAction_GiveCurrency.h/cpp` | Give currency action |
| `FWDlgAction_OpenVendor.h/cpp` | Open vendor action |
| `FWDlgAction_StartQuest.h/cpp` | Start quest action |
| `FWDialogueConditionBase.h` | Abstract condition base class |
| `FWDlgCondition_HasItem.h/cpp` | Has item condition |
| `FWDlgCondition_HasCurrency.h/cpp` | Has currency condition |
| `FWDlgCondition_QuestState.h/cpp` | Quest state condition |
| `FWDlgCondition_SkillLevel.h/cpp` | Skill level condition |
| `FWDialogueSystemModule.h/cpp` | Module implementation |
