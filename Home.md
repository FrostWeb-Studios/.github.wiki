# FrostWeb Studios Plugin Wiki

Official documentation for FrostWeb Studios' Unreal Engine 5 marketplace plugins. Each plugin is designed as an independent, production-ready module that works in any UE5 project.

## Plugins

### Ready for Marketplace

| Plugin | Description | Status |
|--------|-------------|--------|
| [[FW Skill System]] | RS-style skill progression with XP curves, leveling, GAS integration, and milestone rewards | Ready |
| [[FW Faction System]] | Dynamic faction and reputation system with AI integration, replication, and persistence | Ready |

### Near Ready

| Plugin | Description | Status |
|--------|-------------|--------|
| [[FW Guild System]] | Guild management with ranks, permissions, invitations, and HTTP API integration | Near Ready |
| [[FW Party System]] | Beacon-based party networking with join codes, invites, and level transfer persistence | Near Ready |
| [[FW GAS System]] | GAS framework with attribute sets, combo system, ability queueing, and modular actors | Near Ready |
| [[FW AI System]] | MMO-style NPC AI with threat tables, leash mechanics, spawning, and instance scaling | Near Ready |
| [[FW Chat System]] | Socket.IO real-time chat with channels, whispers, slash commands, and guild integration | Near Ready |
| [[FW Inventory System]] | Items, equipment, augmentation, crafting, banking, vendors, and set bonuses | Near Ready |
| [[FW Customization System]] | Race/gender character customization with DMI textures and unlock tracking | Near Ready |
| [[FW Dialogue System]] | Data-driven dialogue trees with conditions, actions, and cross-plugin integration | Near Ready |
| [[FW Quest System]] | Modular quest framework with tasks, conditions, rewards, party support, and daily resets | Near Ready |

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
