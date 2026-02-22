# FW Chat System

Socket.IO-based real-time chat with channels, whispers, slash commands, and guild integration for Unreal Engine 5.

## Status: Near Ready

## Overview

FWChatSystem provides MMO-ready real-time chat using Socket.IO. It features channel-based messaging (local, global, party, guild, whisper, emote, system), slash command parsing, multi-window management, player presence tracking, and extensible guild/party integration via interfaces. Three independent components (Transport, State, Router) can be used together or separately.

## Dependencies

| Module | Required |
|--------|----------|
| SocketIOClient | Yes |
| SIOJson | Yes |
| NetCore | Yes (private) |

## Installation

1. Copy the `FWChatSystem` folder into your project's `Plugins/` directory
2. Enable the plugin and the `SocketIOClient` plugin in your `.uproject` file
3. Add `"FWChatSystem"` to your module's `Build.cs` dependencies

## Quick Start

```cpp
// Create components on your PlayerController
UFWChatStateComponent* State = CreateDefaultSubobject<UFWChatStateComponent>(TEXT("ChatState"));
UFWSocketIOChatTransportComponent* Transport = CreateDefaultSubobject<UFWSocketIOChatTransportComponent>(TEXT("ChatTransport"));
UFWChatRouterComponent* Router = CreateDefaultSubobject<UFWChatRouterComponent>(TEXT("ChatRouter"));

// Wire them together
Router->SetTransportComponent(Transport);
Router->SetStateComponent(State);
Transport->SetChatStateComponent(State);

// Connect to chat server
FFWChatTokenResponse Token = GetTokenFromAPI();
Transport->ConnectWithTokenResponse(Token);

// Listen for messages
State->OnMessageReceived.AddDynamic(this, &AMyController::OnChatMessage);

// Send messages via router (handles slash commands)
Router->SubmitChatInput(TEXT("/w PlayerName Hello!"), EFWChatChannel::Local);
Router->SubmitChatInput(TEXT("Hello everyone!"), EFWChatChannel::Global);
```

## Components

### UFWSocketIOChatTransportComponent

Socket.IO network communication layer. Handles connection, reconnection, message sending/receiving, and presence updates.

#### Connection

| Function | Description |
|----------|-------------|
| `Connect(ServerUrl, AuthToken)` | Connect with JWT token |
| `ConnectWithTokenResponse(TokenResponse)` | Connect using token response struct |
| `Disconnect()` | Disconnect from server |
| `GetConnectionState()` | Get current connection state |
| `IsConnected()` | Check if connected |

#### Sending Messages

| Function | Description |
|----------|-------------|
| `SendMessage(OutgoingMessage)` | Send on any channel |
| `SendLocalMessage(Body)` | Send local/say chat |
| `SendGlobalMessage(Body)` | Send global/world chat |
| `SendWhisper(TargetName, Body)` | Send direct message |
| `SendPartyMessage(Body)` | Send party chat |
| `SendGuildMessage(Body)` | Send guild chat |
| `SendEmote(EmoteText)` | Send emote action |

#### Presence & Groups

| Function | Description |
|----------|-------------|
| `UpdatePresence(ZoneId, Position)` | Update player location |
| `SyncParty(PartyId)` | Join party chat room |
| `LeaveParty()` | Leave party chat |
| `SyncGuild(GuildId)` | Join guild chat room |
| `LeaveGuildChat()` | Leave guild chat |
| `OpenDmConversation(TargetPlayerId)` | Open DM conversation |

#### Integration

| Function | Description |
|----------|-------------|
| `SetChatStateComponent(Component)` | Auto-update state on messages |
| `SetSocketIOClient(Component)` | Use external Socket.IO client |
| `SetGuildProvider(Provider)` | Set external guild provider interface |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnConnectionStateChanged` | `OldState, NewState` | Connection state changed |
| `OnMessageReceived` | `FFWChatMessage` | Chat message received |
| `OnSystemNotice` | `Code, Text` | System notice received |
| `OnPartyUpdated` | `FFWChatPartyInfo` | Party info received |
| `OnGuildRosterReceived` | `GuildId, RosterData` | Guild roster (raw JSON) |
| `OnGuildUpdateReceived` | `UpdateData` | Guild event (raw JSON) |
| `OnError` | `Code, Message` | Error received |

---

### UFWChatStateComponent

Local state management — message history, unread counts, player name cache, presence tracking.

#### Message History

| Function | Description |
|----------|-------------|
| `AddMessage(Message)` | Add message to history |
| `GetMessagesForChannel(Channel)` | Get all messages for a channel |
| `GetAllMessages()` | Get all messages across channels |
| `GetRecentMessages(Count)` | Get last N messages |
| `ClearChannelHistory(Channel)` | Clear specific channel |
| `ClearAllHistory()` | Clear everything |

#### Unread Tracking

| Function | Description |
|----------|-------------|
| `GetUnreadCount(Channel)` | Unread count for channel |
| `GetTotalUnreadCount()` | Total unread across all channels |
| `MarkChannelAsRead(Channel)` | Mark channel as read |
| `MarkAllAsRead()` | Mark all as read |

#### Player Cache

| Function | Description |
|----------|-------------|
| `GetCachedPlayerName(PlayerId, OutName)` | Look up cached name |
| `CachePlayerName(PlayerId, Name)` | Cache a player name |
| `ClearNameCache()` | Clear all cached names |

#### Whisper Tracking

| Function | Description |
|----------|-------------|
| `GetLastWhisperTarget()` | Last received whisper sender |
| `GetLastWhisperSent()` | Last sent whisper recipient |

#### Party & Presence

| Function | Description |
|----------|-------------|
| `GetPartyInfo()` | Current party info |
| `IsInParty()` | Check party membership |
| `UpdatePresence(Presence)` | Update player location |
| `GetPresence(PlayerId)` | Look up player presence |
| `GetPlayersInZone(ZoneId)` | All players in a zone |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnMessageReceived` | `FFWChatMessage` | New message added |
| `OnUnreadCountChanged` | `Channel, Count` | Unread count changed |
| `OnPresenceUpdated` | `FFWChatPresence` | Player presence updated |
| `OnPartyUpdated` | `FFWChatPartyInfo` | Party info changed |

---

### UFWChatRouterComponent

Input processing, slash command parsing, and multi-window management.

#### Input Processing

| Function | Description |
|----------|-------------|
| `SubmitChatInput(RawInput, DefaultChannel)` | Submit raw input (parses slash commands) |
| `SendMessage(Body, Channel, Target)` | Send directly (bypass command parsing) |

#### Slash Commands

| Function | Command | Description |
|----------|---------|-------------|
| `Whisper(Target, Body)` | `/w <player> <msg>` | Send whisper |
| `Reply(Body)` | `/r <msg>` | Reply to last whisper |
| `PartyChat(Body)` | `/p <msg>` | Party message |
| `GuildChat(Body)` | `/g <msg>` | Guild message |
| `Say(Body)` | `/s <msg>` | Local/say message |
| `GlobalChat(Body)` | `/gl <msg>` | Global/world message |
| `Emote(Text)` | `/e <action>` | Emote action |
| *(help)* | `/help` | Show help text |

#### Channel Management

| Function | Description |
|----------|-------------|
| `GetDefaultChannel()` | Get active default channel |
| `SetDefaultChannel(Channel)` | Set active default channel |
| `AddLocalSystemMessage(Text)` | Add local system message |
| `AddLocalErrorMessage(Text)` | Add local error message |

#### Events

| Delegate | Parameters | Description |
|----------|-----------|-------------|
| `OnHelpRequested` | *(none)* | `/help` was typed |
| `OnMessageDisplay` | `FFWChatMessage` | Message ready for UI |
| `OnInputSubmitted` | `RawInput, Channel` | Input submitted |
| `OnChatFocusChanged` | `bIsFocused` | Chat focus changed |
| `OnActiveChannelChanged` | `OldChannel, NewChannel` | Default channel changed |
| `OnChatWindowRequested` | `FFWChatWindowInfo` | Create new window/tab |
| `OnChatWindowClosed` | `Handle` | Close window/tab |

## Interfaces

### IFWChatUIController

Contract between the plugin and your game's PlayerController for input focus and window management.

| Function | Description |
|----------|-------------|
| `ActivateChatInput(Channel)` | Focus chat, switch to GameAndUI mode |
| `DeactivateChatInput()` | Unfocus chat, switch to GameOnly |
| `IsChatInputActive()` | Check if chat is focused |
| `SubmitChatText(Text)` | Submit text then deactivate |
| `RequestChatWindow(Channel, TargetName)` | Create/reuse window |
| `CloseChatWindow(Handle)` | Close window |
| `GetAllChatWindows()` | Get all open windows |
| `SetFocusedChatWindow(Handle)` | Set focus to window |

### IFWChatGuildProvider

External guild system integration — receives real-time guild updates from the chat transport.

| Function | Description |
|----------|-------------|
| `OnGuildRosterReceived(GuildId, RosterData)` | Full roster received |
| `OnGuildUpdateReceived(UpdateData)` | Guild event (join/leave/rank change) |
| `OnGuildInfoUpdated(GuildId, InfoData)` | Guild info changed |
| `OnGuildChatReceived(GuildId, MessageData)` | Guild chat message |

## Core Types

### EFWChatChannel

`Local`, `Party`, `Guild`, `Whisper`, `System`, `Global`, `Emote`

### EFWChatConnectionState

`Disconnected`, `Connecting`, `Connected`, `Reconnecting`, `Failed`

### EFWChatSendResult

`Success`, `NotConnected`, `RateLimited`, `TargetNotFound`, `InvalidMessage`, `NotInParty`, `NotInGuild`, `Muted`, `Failed`

### FFWChatMessage

| Field | Type | Description |
|-------|------|-------------|
| `Channel` | `EFWChatChannel` | Message channel |
| `SenderId` | `FString` | Sender's player ID |
| `SenderDisplayName` | `FString` | Sender's name |
| `TargetId` | `FString` | Target ID (whispers) |
| `TargetDisplayName` | `FString` | Target name (whispers) |
| `Body` | `FString` | Message content |
| `Timestamp` | `int64` | Unix timestamp (ms) |
| `ZoneId` | `FString` | Zone ID (local chat) |
| `Position` | `FVector` | World position (local chat) |
| `bIsOutgoing` | `bool` | From local player |

### FFWChatConfig

| Field | Default | Description |
|-------|---------|-------------|
| `MaxHistoryPerChannel` | 100 | Max messages per channel (10-1000) |
| `MaxMessageLength` | 500 | Max message length (1-2000) |
| `NameCacheDuration` | 300 | Player name cache TTL (seconds) |
| `PresenceUpdateInterval` | 5.0 | Presence update frequency (seconds) |
| `MaxReconnectAttempts` | 10 | Max reconnection attempts |
| `ReconnectBaseDelay` | 1.0 | Initial reconnect delay (seconds) |
| `ReconnectMaxDelay` | 30.0 | Max reconnect delay (seconds) |

## Architecture

```
Game UI / PlayerController
        │
        ▼
UFWChatRouterComponent ──── Slash Command Parsing
        │                   Multi-Window Management
        ▼
UFWSocketIOChatTransportComponent ──── Socket.IO Server
        │                              (WebSocket)
        ▼
UFWChatStateComponent ──── Message History
                           Unread Counts
                           Player Name Cache
                           Presence Tracking
```

### Key Design Patterns

- **Three independent components** that work together or separately
- **Delegate-driven events** for async UI updates
- **Ring buffer history** capped per channel
- **Exponential backoff reconnection** with configurable limits
- **Interface contracts** for clean game-plugin separation
- **Raw JSON for guild events** enabling flexible external integration

## Source Files

| File | Description |
|------|-------------|
| `FWChatTypes.h` | Enums, structs, config, utility functions |
| `FWSocketIOChatTransportComponent.h/cpp` | Socket.IO transport component |
| `FWChatStateComponent.h/cpp` | State management component |
| `FWChatRouterComponent.h/cpp` | Input routing and command parsing |
| `FWChatUIController.h` | UI controller interface |
| `FWChatGuildProvider.h` | Guild provider interface |
| `FWChatSystemModule.h/cpp` | Module implementation |
