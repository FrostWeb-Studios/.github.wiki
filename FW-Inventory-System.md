# FW Inventory System

Complete item management with deterministic generation, equipment, augmentation, crafting, banking, and vendors for Unreal Engine 5.

## Status: Near Ready

## Overview

FWInventorySystem is a comprehensive item and inventory framework inspired by RuneScape, WoW, and Diablo. It features deterministic seed-based item generation, slot-based inventories, an equipment system with GAS integration, an augmentation/perk system, crafting with recipes, a dual-mode banking system (collection tabs + custom tabs), item set bonuses, and vendor NPCs. All data-driven via Data Assets and fully Blueprint-exposed.

## Dependencies

| Module | Required |
|--------|----------|
| GameplayTags | Yes |
| GameplayAbilities | Yes |
| GameplayTasks | Yes |
| Json / JsonUtilities | Yes |
| FWGASSystem | Optional (for stat application) |
| FWSkillSystem | Optional (for crafting XP) |

## Installation

1. Copy the `FWInventorySystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWInventorySystem"` to your module's `Build.cs` dependencies

## Quick Start

```cpp
// Add inventory component to PlayerState
UFWInventoryComponent* Inventory = CreateDefaultSubobject<UFWInventoryComponent>(TEXT("Inventory"));
UFWEquipmentComponent* Equipment = CreateDefaultSubobject<UFWEquipmentComponent>(TEXT("Equipment"));

// Generate an item from a definition
UFWItemDefinition* SwordDef = LoadObject<UFWItemDefinition>(...);
FFWItemInstance Sword = FFWItemInstance::Mint(SwordDef);

// Add to inventory
Inventory->AddItem(Sword);

// Equip it
Equipment->EquipItem(Sword.InstanceId, FGameplayTag::RequestGameplayTag("Equipment.Slot.MainHand"));

// Listen for changes
Inventory->OnItemAdded.AddDynamic(this, &AMyState::OnItemAdded);
Equipment->OnItemEquipped.AddDynamic(this, &AMyState::OnItemEquipped);
```

## Components

### UFWInventoryComponent

Manages item storage across multiple containers. Attached to PlayerState for respawn persistence.

#### Core Operations

| Function | Description |
|----------|-------------|
| `AddItem(Item, TargetSlot, InventoryType)` | Add item to container |
| `RemoveItem(InstanceId, Amount, OutItem)` | Remove by ID |
| `RemoveItemCompletely(InstanceId)` | Remove entire item |
| `MoveItem(FromSlot, ToSlot, FromContainer, ToContainer)` | Move between slots |
| `SplitStack(SourceSlot, Amount, TargetSlot, Type)` | Split a stack |
| `MergeStacks(SourceSlot, TargetSlot, Type)` | Merge two stacks |
| `SwapItems(SlotA, SlotB, ContainerA, ContainerB)` | Swap two items |

#### Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetItemInSlot(Index, Type)` | `FFWItemInstance` | Item at position |
| `GetItemById(InstanceId)` | `FFWItemInstance` | Item by ID |
| `FindItemsByDefinition(DefId)` | `TArray` | All items of type |
| `FindItemsByTag(Tag)` | `TArray` | Items by gameplay tag |
| `CountItemsByDefinition(DefId)` | `int32` | Count of type |
| `HasSpaceForItem(Item, Type)` | `bool` | Check capacity |
| `GetEmptySlotCount(Type)` | `int32` | Empty slots |

#### Organization

| Function | Description |
|----------|-------------|
| `SortInventory(Type)` | Sort by type, quality, name |
| `CompactInventory(Type)` | Remove gaps |
| `StackAll(Type)` | Merge all stackable items |

#### Bank Operations

| Function | Description |
|----------|-------------|
| `DepositToBank(InstanceId, Amount)` | Move item to bank |
| `DepositAllToBank()` | Move all items to bank |
| `WithdrawFromCollection(DefId, Amount)` | Withdraw from collection tab |
| `WithdrawFromCustomTab(TabIdx, SlotIdx, Amount)` | Withdraw from custom tab |
| `RenameCustomTab(TabIndex, NewName)` | Rename a custom tab |

#### Events

| Delegate | Description |
|----------|-------------|
| `OnInventoryChanged` | General inventory change |
| `OnItemAdded` | Item added |
| `OnItemRemoved` | Item removed |
| `OnItemMoved` | Item moved |
| `OnItemStackChanged` | Stack amount changed |
| `OnInventoryFull` | Item rejected (full) |
| `OnBankCollectionChanged` | Bank collection changed |
| `OnBankCustomTabChanged` | Bank custom tab changed |

---

### UFWEquipmentComponent

Manages equipped items with GAS integration for stat application.

#### Equipment Operations

| Function | Description |
|----------|-------------|
| `EquipItem(InstanceId, SlotTag)` | Equip from inventory |
| `EquipItemDirect(Item, SlotTag)` | Direct equip |
| `UnequipSlot(SlotTag, bMoveToInventory)` | Unequip by slot |
| `UnequipItem(InstanceId, bMoveToInventory)` | Unequip by item |
| `SwapEquipment(SlotTag, NewItemId)` | Replace equipped item |
| `UnequipAll(bMoveToInventory)` | Unequip everything |
| `AddSlot(SlotTag, SlotName)` | Add slot at runtime |
| `RemoveSlot(SlotTag)` | Remove slot |

#### Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetEquippedItem(SlotTag)` | `FFWItemInstance` | Item in slot |
| `GetAllEquippedItems()` | `TArray` | All equipped items |
| `IsSlotEmpty(SlotTag)` | `bool` | Check if vacant |
| `IsItemEquipped(InstanceId)` | `bool` | Check if equipped |
| `MeetsRequirements(Def, OutReason)` | `bool` | Validate equip requirements |
| `GetTotalEquipmentStats()` | `TMap` | Summed stats from all items |
| `GetActiveSetBonuses()` | `TMap` | Active set bonuses |

#### Standard Slots

`Head`, `Chest`, `Legs`, `Hands`, `Feet`, `Back`, `MainHand`, `OffHand`, `Amulet`, `Ring1`, `Ring2`, `Belt`, `Ammo`

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnItemEquipped` | `Item, Slot, Previous` | Item equipped |
| `OnItemUnequipped` | `Item, Slot` | Item unequipped |
| `OnEquipmentChanged` | *(none)* | Any equipment change |
| `OnEquipFailed` | `Item, Reason` | Equip validation failed |
| `OnSetBonusChanged` | `Set, ActivePieces` | Set bonus changed |

---

### UFWCraftingComponent

Server-authoritative crafting system with requirement validation, ingredient consumption, and XP rewards.

| Function | Description |
|----------|-------------|
| `StartCrafting(Request)` | Begin crafting (validates, consumes, starts timer) |
| `CancelCrafting()` | Cancel current craft |
| `IsCrafting()` | Check if crafting |
| `GetCraftProgress()` | 0-1 progress |

| Delegate | Description |
|----------|-------------|
| `OnCraftingComplete` | Recipe, bSuccess |
| `OnCraftingProgress` | Recipe, Progress |

---

### UFWVendorComponent

Vendor NPC component with buy/sell operations and stock management.

| Function | Description |
|----------|-------------|
| `OpenVendorUI(Player)` | Show vendor UI |
| `Server_BuyItem(Player, Index, Qty)` | Purchase (server RPC) |
| `Server_SellItem(Player, InstanceId, Qty)` | Sell (server RPC) |
| `GetCurrentStock(Index)` | Available stock |
| `GetBuyPrice(Index)` | Purchase price |
| `GetSellPrice(BaseValue)` | Sale price (with multiplier) |

## Data Assets

### UFWItemDefinition

Central template for item archetypes. Defines everything about an item type.

| Section | Key Properties |
|---------|---------------|
| **Identity** | `ItemId`, `DisplayName`, `Description`, `Icon`, `Mesh` |
| **Classification** | `ItemType`, `EquipmentType`, `ItemTags`, `EquipmentSlotTag` |
| **Stacking** | `MaxStackSize`, `bStackable` |
| **Value** | `BaseValue` (copper), `BindingType` |
| **Requirements** | `EquipRequirements` (level, skills, class tags) |
| **Stats** | `BaseStats` (TMap<FGameplayTag, float>), `AffixRules` |
| **GAS** | `EquipmentEffectClass`, `PassiveEffects`, `OnUseEffects`, `GrantedAbilities` |
| **Augmentation** | `bAugmentable`, `AugmentGizmoSlots`, `ChargeDrainRate` |
| **Set** | `ItemSet` reference |
| **Durability** | `bHasDurability`, `MaxDurability` |
| **Sockets** | `SocketCount`, `SocketTypeTag` |

### UFWRecipeDefinition

Crafting recipe with ingredients, outputs, skill requirements, and XP rewards.

| Property | Description |
|----------|-------------|
| `Ingredients` | Required items (with consumed flag) |
| `SkillRequirements` | Required skill levels |
| `Outputs` | Produced items (with success chance) |
| `CraftingTime` | Duration in seconds (0 = instant) |
| `RequiredStationType` | Crafting station tag |
| `XPReward` | Skill XP on completion |

### UFWPerkDefinition

Augmentation perk with per-rank scaling, trigger conditions, and GAS integration.

| Property | Description |
|----------|-------------|
| `PerkId` | Unique identifier |
| `TriggerType` | When perk activates (Passive, OnHit, OnKill, Periodic, etc.) |
| `MaxRank` | Maximum perk rank (1-6) |
| `Ranks` | Per-rank config (value, proc chance, cooldown, effect class) |
| `CompatibleGizmoTypes` | Which equipment types accept this perk |
| `IncompatiblePerks` | Mutually exclusive perks |
| `StatModifiersPerRank` | Stats scaled by rank |

### UFWItemSetDefinition

Item set with tiered bonuses when wearing multiple pieces.

| Property | Description |
|----------|-------------|
| `SetPieces` | All items in the set |
| `SetBonuses` | Bonuses at piece count thresholds (stats, effects, abilities) |

### Other Data Assets

| Asset | Description |
|-------|-------------|
| `UFWRecipeDatabase` | Collection of all recipes, indexed by station/category |
| `UFWSpawnTable` | Weighted NPC spawn table |
| `UFWGizmoDefinition` | Gizmo shell template (quality affects perk chances) |
| `UFWVendorInventory` | Vendor stock and pricing configuration |
| `UFWBankTabMapping` | Auto-sort rules for bank collection tabs |

## Item Instance System

### FFWItemInstance

Runtime representation of an item. Deterministic seed-based generation enables compact storage.

#### Key Methods

| Function | Description |
|----------|-------------|
| `Mint(Definition, bLegendaryLock, ForcedSeed)` | Create new item (static factory) |
| `MintStacked(Source, Amount)` | Create stacked copy |
| `GenerateFromSeed(Definition)` | Generate stats from seed |
| `RecalculateFinalStats(Definition)` | Recompute final stats |
| `CanStackWith(Other)` | Check stack compatibility |
| `BindTo(PlayerId, BindType)` | Bind to player |
| `Augment(Definition)` | Apply augmentation |
| `InstallGizmo(Gizmo, SlotIndex)` | Install gizmo |
| `RemoveGizmo(SlotIndex, OutGizmo)` | Remove gizmo |
| `ToPayload()` / `FromPayload()` | Serialize/deserialize |
| `ToJson()` / `FromJson()` | JSON serialization |
| `NetSerialize()` | Network serialization |

### Item Quality Tiers

`Common`, `Uncommon`, `Rare`, `Epic`, `Legendary`, `Mythic`, `Artifact`

### Item Types

`Equipment`, `Consumable`, `Material`, `QuestItem`, `Currency`, `Augment`, `Gizmo`, `Cosmetic`, `Misc`

## Banking System

### Collection Tabs (6 fixed)

Auto-sorted fungible storage by category:

| Tab | Contents |
|-----|----------|
| Mining | Ores, bars |
| Woodcutting | Logs, planks |
| Magic | Runes, gems |
| Consumables | Potions, food |
| Crafting | Augments, components |
| Gathering | Fish, herbs, seeds |

Items auto-route based on `UFWBankTabMapping` rules. Stack by definition (not instance). Max stack: 999,999.

### Custom Tabs (4 player-managed)

Unique item storage for non-collection items. Player-named tabs with a configurable default deposit target.

## Subsystem

### UFWInventorySubsystem

GameInstance subsystem for global inventory operations.

| Function | Description |
|----------|-------------|
| `GetItemDefinition(ItemId)` | Look up definition by name |
| `GetPerkDefinition(PerkId)` | Look up perk by name |
| `LoadAllDefinitions()` | Async load all definitions |
| `SaveInventoryToApi(PlayerId, Items)` | Persist to API |
| `LoadInventoryFromApi(PlayerId)` | Load from API |
| `GenerateRandomItem(LootTable, Level, Luck)` | Loot table generation |
| `ValidateItem(Item)` | Check for tampering |

## Serialization

`UFWInventorySerializationLibrary` provides Blueprint-exposed serialization in multiple formats: JSON, encoded string (`FWI|v|...`), payload struct, and network serialization. Supports augmentation data, container state, and version migration.

## Architecture

```
Data Layer                  Runtime Layer               Network Layer
──────────                  ─────────────               ─────────────
UFWItemDefinition     →  FFWItemInstance          →  FFWItemPayload
UFWRecipeDefinition   →  UFWCraftingComponent     →  Server RPCs
UFWPerkDefinition     →  FFWAugmentData           →  JSON / API
UFWItemSetDefinition  →  UFWEquipmentComponent    →  GAS Effects
UFWVendorInventory    →  UFWVendorComponent       →  Replication

Storage Layer
─────────────
UFWInventoryComponent
├── Backpack (FFWInventoryContainer)
├── BankData (FFWBankData)
│   ├── CollectionTabs[6] (fungible)
│   └── CustomTabs[4] (unique items)
└── Items (TArray<FFWItemInstance>)

UFWInventorySubsystem (GameInstance)
├── Definition Caches
├── API Operations
└── Item Generation
```

## Source Files

| File | Description |
|------|-------------|
| `FWItemTypes.h` | Enums, core structs (affixes, quality, binding) |
| `FWItemDefinition.h/cpp` | Item template data asset |
| `FWItemInstance.h/cpp` | Runtime item with deterministic generation |
| `FWInventoryComponent.h/cpp` | Inventory management component |
| `FWEquipmentComponent.h/cpp` | Equipment management component |
| `FWCraftingComponent.h/cpp` | Crafting execution component |
| `FWRecipeDefinition.h/cpp` | Recipe data asset |
| `FWRecipeDatabase.h/cpp` | Recipe collection |
| `FWPerkDefinition.h/cpp` | Augmentation perk data asset |
| `FWGizmoDefinition.h/cpp` | Gizmo shell data asset |
| `FWItemSetDefinition.h/cpp` | Item set bonuses |
| `FWBankTypes.h` | Bank enums and structs |
| `FWBankTabMapping.h/cpp` | Auto-sort mapping asset |
| `FWVendorComponent.h/cpp` | Vendor NPC component |
| `FWVendorInventory.h/cpp` | Vendor stock data asset |
| `FWInventorySubsystem.h/cpp` | Global inventory subsystem |
| `FWInventorySerializationLibrary.h/cpp` | Serialization utilities |
| `FWInventorySystemModule.h/cpp` | Module implementation |
