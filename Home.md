# FrostWeb Studios Plugin Wiki

Official documentation for FrostWeb Studios' Unreal Engine 5 marketplace plugins. Each plugin is designed as an independent, production-ready module that works in any UE5 project.

## Plugins

### Ready for Marketplace

| Plugin | Description | Status |
|--------|-------------|--------|
| [[FW Skill System]] | RS-style skill progression with XP curves, leveling, GAS integration, and milestone rewards | Ready |
| [[FW Faction System]] | Dynamic faction and reputation system with AI integration, replication, and persistence | Ready |

### In Development

| Plugin | Description | Status |
|--------|-------------|--------|
| [[FW Guild System]] | Player guild management with ranks, permissions, and replicated state | Near Ready |
| [[FW Party System]] | Beacon-based party networking with invites, leader migration, and session management | Near Ready |
| [[FW GAS System]] | Gameplay Ability System wrapper with attribute sets, effects, and UI helpers | Near Ready |
| [[FW AI System]] | AI behavior framework with threat tables, leash/patrol systems, and spawners | Near Ready |
| [[FW Chat System]] | Socket.IO-based real-time chat with channels, whispers, and commands | In Progress |
| [[FW Inventory System]] | Item management with slots, stacking, drag-drop, and equipment | In Progress |
| [[FW Customization System]] | Character customization with mesh-merge and material overrides | In Progress |
| [[FW Dialogue System]] | Node-based dialogue graphs with conditions, actions, and quest hooks | In Progress |
| [[FW Quest System]] | Quest state machine with objectives, tracking, and rewards | In Progress |

## Getting Started

1. Copy the desired plugin folder into your project's `Plugins/` directory
2. Enable the plugin in your `.uproject` file or via **Edit > Plugins**
3. Add the module dependency in your game module's `Build.cs`
4. Restart the editor

## Requirements

- Unreal Engine 5.4+
- Each plugin lists its specific dependencies on its wiki page

## Support

- [FrostWeb Studios Website](https://frostweb.studio)
- [Discord Community](https://discord.gg/frostweb)
- [GitHub Issues](https://github.com/FrostWeb-Studios/.github/issues)
