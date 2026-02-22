# FW Party System

Beacon-based party networking with invites, join codes, leader migration, and level transfer persistence for Unreal Engine 5.

## Status: Near Ready

## Overview

FWPartySystem provides a production-ready party system using Unreal Engine's Online Beacon framework. Parties persist across level transfers, support configurable sizes (2-16 players), join codes, privacy modes, and optional FWChatSystem integration for party chat channels.

## Dependencies

| Module | Required |
|--------|----------|
| OnlineSubsystem | Yes |
| OnlineSubsystemUtils | Yes |
| NetCore | Yes |
| FWChatSystem | Optional (compile-time) |

## Installation

1. Copy the `FWPartySystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWPartySystem"` to your module's `Build.cs` dependencies
4. Ensure OnlineSubsystem and OnlineSubsystemUtils plugins are enabled

## Quick Start

```cpp
// Server: Initialize the beacon host
UGameInstance* GI = GetGameInstance();
UFWPartyManagerSubsystem* Subsystem = GI->GetSubsystem<UFWPartyManagerSubsystem>();
Subsystem->InitializeBeaconHost(15000);

// Client: Add component to PlayerController
UFWPartyManagerComponent* PartyComp = NewObject<UFWPartyManagerComponent>(PlayerController);
PlayerController->AddInstanceComponent(PartyComp);
PartyComp->RegisterComponent();

// Bind events
PartyComp->OnJoinedParty.AddDynamic(this, &AMyController::OnJoinedParty);
PartyComp->OnLeftParty.AddDynamic(this, &AMyController::OnLeftParty);
PartyComp->OnMemberJoined.AddDynamic(this, &AMyController::OnMemberJoined);

// Create or join a party
PartyComp->CreateParty("My Party", 4, EFWPartyPrivacy::Open);
// or
PartyComp->JoinPartyByCode("ABC123");
```

## Components

### UFWPartyManagerComponent

The player-facing party API. Attach to a PlayerController. Automatically communicates with the server via beacon RPCs.

**Category:** Party | **Blueprint Spawnable:** Yes | **Replicates:** Owner Only

#### Party Creation & Joining

| Function | Description |
|----------|-------------|
| `CreateParty(Name, MaxMembers, Privacy)` | Create a new party (creator becomes leader) |
| `JoinPartyByCode(JoinCode)` | Join a party by its 6-character code |
| `AcceptInvitation(InvitationId)` | Accept a pending invitation |
| `DeclineInvitation(InvitationId)` | Decline a pending invitation |
| `LeaveParty()` | Leave the current party |

#### Leader Actions

| Function | Description |
|----------|-------------|
| `InvitePlayer(PlayerId)` | Invite a player to the party |
| `KickMember(MemberId)` | Kick a member from the party |
| `PromoteToLeader(MemberId)` | Transfer leadership to another member |
| `SetPartyPrivacy(NewPrivacy)` | Change party privacy (Open/InviteOnly) |
| `SetMaxMembers(NewMax)` | Change maximum member limit |
| `DisbandParty()` | Disband the entire party |

#### Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `IsInParty()` | `bool` | Whether player is in a party |
| `IsPartyLeader()` | `bool` | Whether player is party leader |
| `GetCurrentParty()` | `FFWPartyInfo` | Current party information |
| `GetPendingInvitations()` | `TArray<FFWPartyInvitation>` | Pending invitations |
| `GetLocalMemberId()` | `FGuid` | Local player's member ID |

#### Chat Integration

| Function | Description |
|----------|-------------|
| `SetChatTransport(UActorComponent*)` | Set Socket.IO transport for party chat |
| `IsChatIntegrationAvailable()` | Returns true if FWChatSystem is available (static) |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnJoinedParty` | `PartyInfo` | Successfully joined/created party |
| `OnLeftParty` | *(none)* | Left or kicked from party |
| `OnJoinPartyResult` | `Result, PartyInfo` | Any join attempt result |
| `OnPartyUpdated` | `PartyId, PartyInfo` | Party info changed |
| `OnPartyDisbanded` | `PartyId` | Party was disbanded |
| `OnMemberJoined` | `PartyId, Member` | A member joined |
| `OnMemberLeft` | `PartyId, Member` | A member left |
| `OnMemberKicked` | `PartyId, Member` | A member was kicked |
| `OnLeaderChanged` | `PartyId, NewLeader` | Leadership transferred |
| `OnInvitationReceived` | `Invitation` | Invitation received |

---

### UFWPartyManagerSubsystem

Server-side GameInstance subsystem that manages all party state. Persists across level transfers.

#### Beacon Management

| Function | Description |
|----------|-------------|
| `InitializeBeaconHost(Port)` | Start beacon listener (default port 15000) |
| `ShutdownBeaconHost()` | Stop beacon listener |
| `IsBeaconHostActive()` | Check if beacon is running |

#### Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetParty(PartyId)` | `bool` | Get party by ID |
| `GetPartyByCode(JoinCode)` | `bool` | Get party by join code |
| `GetPartyForMember(MemberId)` | `bool` | Get party containing a member |
| `GetAllParties()` | `TArray<FFWPartyInfo>` | All active parties |
| `GetPendingInvitations(PlayerId)` | `TArray<FFWPartyInvitation>` | Unexpired invitations for player |

#### Configuration

```cpp
UPROPERTY(EditAnywhere)
FFWPartySettings Settings;
```

---

### AFWPartyBeaconHost

Server-side beacon listener. Spawned by the subsystem on a configurable port (default 15000).

### AFWPartyBeaconClient

Client-side beacon connection. Handles RPC communication between client `UFWPartyManagerComponent` and server `AFWPartyHostObject`.

### AFWPartyHostObject

Server-side beacon host object. Receives client RPCs, delegates operations to the subsystem, and broadcasts results to affected clients.

## Core Types

### FFWPartyInfo

| Field | Type | Description |
|-------|------|-------------|
| `PartyId` | `FGuid` | Unique party identifier |
| `PartyName` | `FString` | Display name |
| `JoinCode` | `FString` | 6-character join code |
| `Privacy` | `EFWPartyPrivacy` | Open or InviteOnly |
| `MaxMembers` | `int32` | Maximum capacity (2-16) |
| `Members` | `TArray<FFWPartyMemberInfo>` | Current members |
| `CreatedAt` | `FDateTime` | Creation timestamp |

Helper methods: `IsValid()`, `IsFull()`, `GetMemberCount()`, `GetLeader()`, `GetMember(MemberId)`, `HasMember(MemberId)`

### FFWPartyMemberInfo

| Field | Type | Description |
|-------|------|-------------|
| `MemberId` | `FGuid` | Unique member identifier |
| `DisplayName` | `FString` | Player display name |
| `UniqueNetId` | `FUniqueNetIdRepl` | OnlineSubsystem network ID |
| `Role` | `EFWPartyRole` | Leader, Member, or Pending |
| `bIsOnline` | `bool` | Online status |
| `JoinedAt` | `FDateTime` | Join timestamp |

### FFWPartyInvitation

| Field | Type | Description |
|-------|------|-------------|
| `InvitationId` | `FGuid` | Unique invitation ID |
| `PartyId` | `FGuid` | Target party ID |
| `PartyName` | `FString` | Party display name |
| `InviterName` | `FString` | Who sent the invite |
| `InviteeId` | `FGuid` | Who is invited |
| `ExpiresAt` | `FDateTime` | Expiration time (default +5 min) |

### FFWPartySettings

| Field | Default | Range | Description |
|-------|---------|-------|-------------|
| `DefaultMaxMembers` | 4 | 2-16 | Default max for new parties |
| `InvitationExpirySeconds` | 300 | 60-3600 | How long invites stay valid |
| `JoinCodeLength` | 6 | 4-10 | Join code character length |
| `DefaultPrivacy` | Open | - | Default privacy mode |
| `bAutoSyncWithChat` | true | - | Auto-sync with FWChatSystem |

### EFWPartyRole

| Value | Description |
|-------|-------------|
| `Leader` | Party leader (can manage invites, kick, settings) |
| `Member` | Regular member |
| `Pending` | Pending invitation (UI only) |

### EFWPartyPrivacy

| Value | Description |
|-------|-------------|
| `Open` | Anyone with the code can join |
| `InviteOnly` | Requires a sent invitation to join |

### EFWPartyJoinResult

| Value | Description |
|-------|-------------|
| `Success` | Joined successfully |
| `PartyFull` | Party at max capacity |
| `PartyNotFound` | Invalid code or ID |
| `AlreadyInParty` | Already in another party |
| `InvalidCode` | Bad join code format |
| `InviteRequired` | Party is InviteOnly |
| `InviteExpired` | Invitation has expired |
| `Banned` | Reserved for future use |
| `ConnectionFailed` | Beacon connection unavailable |

## Architecture

```
Client Side                          Server Side
────────────                         ───────────
UFWPartyManagerComponent             UFWPartyManagerSubsystem
        │                                    ▲
        ▼                                    │
AFWPartyBeaconClient ──── RPC ────► AFWPartyHostObject
                                             │
                                    AFWPartyBeaconHost
                                    (Port 15000)
```

### Network Flow

1. **Client** calls a function on `UFWPartyManagerComponent`
2. Component sends a **Server RPC** via `AFWPartyBeaconClient`
3. `AFWPartyHostObject` receives the RPC and delegates to `UFWPartyManagerSubsystem`
4. Subsystem validates and mutates state
5. Host object sends **Client RPCs** back to affected beacon clients
6. Client components fire delegate events for UI binding

### Key Design Decisions

- **Beacon Persistence**: `bOnlyRelevantToOwner = true` keeps clients connected across seamless travel
- **Subsystem as Source of Truth**: All state lives in `UFWPartyManagerSubsystem` (GameInstance scope)
- **Server-Authoritative**: All validation happens server-side before state changes
- **Reliable RPCs**: All network calls use `Reliable` for guaranteed delivery
- **Join Code Generation**: 6-character codes using A-Z (excluding I/O) and 2-9 (excluding 0/1) to avoid confusion
- **Auto-Cleanup**: Expired invitations cleaned up every 60 seconds via timer

## Source Files

| File | Description |
|------|-------------|
| `FWPartyTypes.h` | Structs, enums, and settings |
| `FWPartyManagerComponent.h/cpp` | Client-facing party API component |
| `FWPartyManagerSubsystem.h/cpp` | Server-side state management subsystem |
| `FWPartyBeaconHost.h/cpp` | Beacon listener |
| `FWPartyBeaconClient.h/cpp` | Beacon client connection |
| `FWPartyHostObject.h/cpp` | Server-side RPC handler and broadcaster |
| `FWPartySystemModule.h/cpp` | Module implementation |
