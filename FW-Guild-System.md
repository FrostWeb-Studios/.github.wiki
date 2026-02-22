# FW Guild System

Full-featured guild management with ranks, permissions, invitations, and HTTP API integration for Unreal Engine 5.

## Status: Near Ready

## Overview

FWGuildSystem provides a complete guild management solution that communicates with a backend HTTP API. It supports guild creation, member management with hierarchical ranks, bitmask-based permissions, invitation workflows, audit logging, and optional real-time updates via FWChatSystem integration.

## Dependencies

| Module | Required |
|--------|----------|
| HTTP | Yes |
| Json / JsonUtilities | Yes |
| FWChatSystem | Optional (compile-time) |

When FWChatSystem is detected at build time, the module defines `WITH_FWCHATSYSTEM=1` and enables real-time guild event streaming via Socket.IO.

## Installation

1. Copy the `FWGuildSystem` folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file
3. Add `"FWGuildSystem"` to your module's `Build.cs` dependencies
4. (Optional) Also enable FWChatSystem for real-time updates

## Quick Start

```cpp
// Add components to your PlayerController or Character
UFWGuildManagerComponent* GuildManager = CreateDefaultSubobject<UFWGuildManagerComponent>(TEXT("GuildManager"));
UFWGuildStateComponent* GuildState = CreateDefaultSubobject<UFWGuildStateComponent>(TEXT("GuildState"));
UFWGuildChatIntegrationComponent* ChatIntegration = CreateDefaultSubobject<UFWGuildChatIntegrationComponent>(TEXT("GuildChatIntegration"));

// Configure the API endpoint
GuildManager->SetApiBaseUrl(TEXT("https://your-api.com/api/v1"));
GuildManager->SetAuthToken(PlayerAuthToken);
GuildManager->SetLocalPlayerId(PlayerId);

// Link state component for automatic updates
GuildManager->SetGuildStateComponent(GuildState);

// Listen for events
GuildManager->OnGuildCreated.AddDynamic(this, &AMyController::OnGuildCreated);
GuildState->OnGuildInfoChanged.AddDynamic(this, &AMyController::OnGuildChanged);

// Create a guild
GuildManager->CreateGuild(TEXT("My Guild"), TEXT("MG"), TEXT("A cool guild"));
```

## Components

### UFWGuildManagerComponent

The API communication layer. Handles all HTTP requests to the backend, parses JSON responses, and broadcasts operation results via delegates.

**Category:** Guild | **Blueprint Spawnable:** Yes

#### Configuration

| Function | Description |
|----------|-------------|
| `SetApiBaseUrl(FString)` | Set the API base URL (e.g., `http://localhost:8080/api/v1`) |
| `SetAuthToken(FString)` | Set Bearer authorization token |
| `SetLocalPlayerId(FString)` | Set local player ID for permission checks |
| `SetGuildStateComponent(UFWGuildStateComponent*)` | Link to state component for auto-updates |

#### Guild Operations

| Function | Description |
|----------|-------------|
| `CreateGuild(Name, Tag, Description)` | Create a new guild |
| `FetchMyGuild()` | Fetch the local player's current guild |
| `FetchGuildById(GuildId)` | Fetch any guild by ID |
| `UpdateGuildInfo(Name, Tag, Description, MOTD)` | Update guild information |
| `DisbandGuild()` | Disband the guild (requires Disband permission) |
| `LeaveGuild()` | Leave the current guild |
| `SearchGuilds(Query, Limit, Offset)` | Search guilds by name/tag |
| `TransferLeadership(NewLeaderPlayerId)` | Transfer guild leadership |

#### Member Management

| Function | Description |
|----------|-------------|
| `InvitePlayer(PlayerId)` | Invite a player to the guild |
| `KickMember(PlayerId)` | Kick a member (lower rank only) |
| `SetMemberRank(PlayerId, NewRankId)` | Change a member's rank |

#### Invitation Management

| Function | Description |
|----------|-------------|
| `FetchPendingInvitations()` | Fetch pending invitations for local player |
| `AcceptInvitation(InvitationId)` | Accept an invitation and join the guild |
| `DeclineInvitation(InvitationId)` | Decline an invitation |

#### Rank Management

| Function | Description |
|----------|-------------|
| `CreateRank(Name, Priority, Permissions)` | Create a new rank |
| `UpdateRank(RankId, Name, Priority, Permissions)` | Update a rank |
| `DeleteRank(RankId, ReassignToRankId)` | Delete a rank, reassigning members |

#### Audit Log

| Function | Description |
|----------|-------------|
| `FetchAuditLog(Limit, Offset)` | Fetch guild audit log with pagination |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnOperationComplete` | `Result, Message` | Any operation completes |
| `OnGuildCreated` | `Result, GuildInfo` | Guild creation completes |
| `OnSearchComplete` | `Result, SearchResult` | Guild search completes |
| `OnGuildDetailsFetched` | `Result, GuildDetails` | Guild details fetched |
| `OnInvitationsFetched` | `Result, Invitations` | Invitations fetched |
| `OnAuditLogsFetched` | `Result, Logs` | Audit logs fetched |

---

### UFWGuildStateComponent

Local state management layer. Maintains guild roster, ranks, online status, and pending invitations. Purely local state (non-replicated).

**Category:** Guild | **Blueprint Spawnable:** Yes

#### Guild Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `IsInGuild()` | `bool` | Whether player is in a guild |
| `GetGuildDetails()` | `FFWGuildDetails&` | Full guild details |
| `GetGuildInfo()` | `FFWGuildInfo&` | Basic guild info |
| `GetGuildId()` | `FString` | Current guild ID |

#### Member Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetMembers()` | `TArray<FFWGuildMember>&` | All guild members |
| `GetOnlineMembers()` | `TArray<FFWGuildMember>` | Online members only |
| `GetOnlineMemberCount()` | `int32` | Count of online members |
| `GetMemberById(PlayerId, OutMember)` | `bool` | Find a member by ID |
| `GetLocalMember(OutMember)` | `bool` | Get local player's member info |
| `IsLocalPlayerGuildMaster()` | `bool` | Check if local player is guild master |

#### Permission Checks

| Function | Returns | Description |
|----------|---------|-------------|
| `HasPermission(Permission)` | `bool` | Check if local player has a permission |
| `CanPerformActionOnMember(TargetId, Permission)` | `bool` | Check if action is allowed on target (rank hierarchy) |

#### Rank Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `GetRanks()` | `TArray<FFWGuildRank>&` | All ranks sorted by priority |
| `GetRankById(RankId, OutRank)` | `bool` | Find rank by ID |
| `GetAssignableRanks()` | `TArray<FFWGuildRank>` | Ranks assignable by local player |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnGuildInfoChanged` | `GuildDetails` | Guild info/roster changed |
| `OnGuildUpdateEvent` | `Event` | Real-time update event received |
| `OnInvitationReceived` | `Invitation` | New invitation received |
| `OnInvitationsChanged` | `Invitations` | Pending invitations list changed |
| `OnMemberStatusChanged` | `PlayerId, DisplayName, bIsOnline` | Member online status changed |
| `OnGuildLeft` | *(none)* | Player left or was removed from guild |

---

### UFWGuildChatIntegrationComponent

Bridges FWChatSystem and FWGuildSystem for real-time guild events. When FWChatSystem is available, it receives guild roster/update events from Socket.IO and forwards them to the state component.

**Category:** Guild | **Blueprint Spawnable:** Yes

| Function | Description |
|----------|-------------|
| `SetGuildStateComponent(UFWGuildStateComponent*)` | Link to state component |
| `SetGuildManagerComponent(UFWGuildManagerComponent*)` | Link to manager component |
| `SetChatTransport(UActorComponent*)` | Set Socket.IO chat transport |
| `IsChatSystemAvailable()` | Returns true if FWChatSystem plugin is available |

Auto-discovers sibling components on the same actor during BeginPlay.

## Permissions

Permissions use a bitmask system matching the backend API:

| Permission | Value | Description |
|------------|-------|-------------|
| `None` | 0 | No permissions |
| `Invite` | 1 | Can invite new members |
| `Kick` | 2 | Can kick members (lower rank) |
| `Promote` | 4 | Can promote members |
| `Demote` | 8 | Can demote members |
| `EditInfo` | 16 | Can edit guild name, MOTD, description |
| `EditRanks` | 32 | Can create/modify/delete ranks |
| `Disband` | 64 | Can disband the guild |
| `ViewAuditLog` | 128 | Can view guild audit log |

## Core Types

### FFWGuildInfo

Basic guild information.

| Field | Type | Description |
|-------|------|-------------|
| `GuildId` | `FString` | Unique guild ID |
| `Name` | `FString` | Guild name |
| `Tag` | `FString` | Short identifier |
| `Description` | `FString` | Guild description |
| `MOTD` | `FString` | Message of the day |
| `LeaderId` | `FString` | Guild master's player ID |
| `MemberCount` | `int32` | Current member count |
| `MaxMembers` | `int32` | Maximum capacity (default 100) |
| `Level` | `int32` | Guild level |
| `Experience` | `int64` | Guild XP |
| `CreatedAt` | `FDateTime` | Creation timestamp |

### FFWGuildRank

| Field | Type | Description |
|-------|------|-------------|
| `RankId` | `FString` | Unique rank ID |
| `Name` | `FString` | Display name |
| `Priority` | `int32` | 0 = Guild Master, higher = lower rank |
| `Permissions` | `int32` | Permission bitmask |

### FFWGuildMember

| Field | Type | Description |
|-------|------|-------------|
| `PlayerId` | `FString` | Unique player ID |
| `DisplayName` | `FString` | Display name |
| `RankId` | `FString` | Current rank ID |
| `RankName` | `FString` | Rank display name |
| `RankPriority` | `int32` | Rank priority |
| `Permissions` | `int32` | Permission bitmask from rank |
| `bIsOnline` | `bool` | Online status |
| `JoinedAt` | `FDateTime` | Join timestamp |
| `Note` | `FString` | Optional note |

### FFWGuildInvitation

| Field | Type | Description |
|-------|------|-------------|
| `InvitationId` | `FString` | Unique invitation ID |
| `GuildId` | `FString` | Guild ID |
| `GuildName` | `FString` | Guild name |
| `GuildTag` | `FString` | Guild tag |
| `GuildMemberCount` | `int32` | Current member count |
| `InviterId` | `FString` | Inviter's player ID |
| `InviterName` | `FString` | Inviter's display name |
| `CreatedAt` | `FDateTime` | Creation timestamp |
| `ExpiresAt` | `FDateTime` | Expiration timestamp |

### FFWGuildDetails

Extends guild info with full roster and rank data.

| Field | Type | Description |
|-------|------|-------------|
| `Info` | `FFWGuildInfo` | Basic guild info |
| `Ranks` | `TArray<FFWGuildRank>` | All guild ranks |
| `Members` | `TArray<FFWGuildMember>` | All guild members |

### EFWGuildOperationResult

| Value | Description |
|-------|-------------|
| `Success` | Operation completed |
| `NetworkError` | Network error or server unreachable |
| `Unauthorized` | Not authenticated |
| `NoPermission` | Permission denied |
| `GuildNotFound` | Guild not found |
| `PlayerNotFound` | Player not found |
| `MemberNotFound` | Member not found |
| `RankNotFound` | Rank not found |
| `InvitationNotFound` | Invitation not found or expired |
| `AlreadyInGuild` | Already in a guild |
| `NotInGuild` | Not in a guild |
| `DuplicateNameOrTag` | Name or tag already taken |
| `GuildFull` | At maximum capacity |
| `AlreadyInvited` | Target already has pending invitation |
| `CannotTargetRank` | Cannot act on higher/equal rank |
| `InvalidRequest` | Invalid request data |
| `Failed` | Generic failure |

### EFWGuildUpdateType

Real-time event types from the chat server:

`MemberJoined`, `MemberLeft`, `MemberKicked`, `MemberPromoted`, `MemberDemoted`, `MemberOnline`, `MemberOffline`, `GuildInfoUpdated`, `GuildDisbanded`, `RankCreated`, `RankUpdated`, `RankDeleted`, `LeadershipTransferred`

## HTTP API Endpoints

The manager component communicates with the following backend endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/guilds` | Create guild |
| `GET` | `/guilds/me` | Get player's guild |
| `GET` | `/guilds/{id}` | Get guild by ID |
| `PUT` | `/guilds/{id}` | Update guild info |
| `DELETE` | `/guilds/{id}` | Disband guild |
| `POST` | `/guilds/leave` | Leave guild |
| `GET` | `/guilds/search?q=&limit=&offset=` | Search guilds |
| `POST` | `/guilds/{id}/transfer` | Transfer leadership |
| `POST` | `/guilds/{id}/invitations` | Send invitation |
| `GET` | `/guilds/invitations` | Get pending invitations |
| `POST` | `/guilds/invitations/{id}/accept` | Accept invitation |
| `POST` | `/guilds/invitations/{id}/decline` | Decline invitation |
| `DELETE` | `/guilds/{id}/members/{playerId}` | Kick member |
| `PUT` | `/guilds/{id}/members/{playerId}/rank` | Set member rank |
| `POST` | `/guilds/{id}/ranks` | Create rank |
| `PUT` | `/guilds/{id}/ranks/{rankId}` | Update rank |
| `DELETE` | `/guilds/{id}/ranks/{rankId}` | Delete rank |
| `GET` | `/guilds/{id}/audit?limit=&offset=` | Get audit log |

All responses follow the envelope format: `{"success": bool, "data": {...}, "error": {...}}`

## Architecture

```
Three-Component Design:

UFWGuildManagerComponent ──── HTTP API Backend
        │                          │
        ▼                          ▼
   JSON Parsing              Chat Server Events
        │                          │
        ▼                          ▼
UFWGuildStateComponent ◄── UFWGuildChatIntegrationComponent
        │
        ▼
   UI / Blueprints
```

1. **Manager** handles all HTTP communication and JSON parsing
2. **State** maintains local guild data and provides query/permission APIs
3. **Chat Integration** bridges real-time events from Socket.IO to state updates

## Source Files

| File | Description |
|------|-------------|
| `FWGuildTypes.h/cpp` | Enums, structs, and utility functions |
| `FWGuildManagerComponent.h/cpp` | HTTP API communication component |
| `FWGuildStateComponent.h/cpp` | Local state management component |
| `FWGuildChatIntegrationComponent.h/cpp` | Chat system bridge component |
| `FWGuildSystemModule.h/cpp` | Module implementation |
| `FWGuildSystem.Build.cs` | Build configuration with optional FWChatSystem detection |
