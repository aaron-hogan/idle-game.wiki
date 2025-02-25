# Resource Management

Resource management is one of the core systems in the Idle Game. This document describes how resources are defined, accumulated, and spent.

## Overview

Resources are the primary currency in the game. Players accumulate resources over time and spend them to purchase upgrades and unlock new features.

## Resource Types

The game includes several types of resources:

- **Community Support** - The primary resource, generated automatically over time
- **Knowledge** - Unlocked after reaching certain milestones, used for advanced upgrades
- **Influence** - Used to affect the rate at which other resources accumulate
- **Materials** - Physical resources used for building upgrades

## Resource Generation

Resources are generated in several ways:

1. **Base Generation** - Each resource has a base generation rate
2. **Multipliers** - Upgrades can increase the generation rate
3. **Buildings** - Certain buildings generate specific resources
4. **Events** - Random events can provide resource bonuses

## Resource Spending

Resources can be spent on:

1. **Upgrades** - Permanent improvements to resource generation
2. **Buildings** - Structures that provide various benefits
3. **Projects** - One-time initiatives that provide large bonuses
4. **Special Actions** - Activities that provide temporary benefits

## Implementation

Resources are implemented in the `ResourceSystem` class, which handles:

- Tracking current resource amounts
- Calculating generation rates
- Processing resource gains and expenditures
- Handling resource caps and overflow

### Key Components

- `ResourceDefinition` - Defines the properties of a resource
- `ResourceManager` - Manages all resources in the game
- `ResourceCalculator` - Handles the math for resource generation

## Integration with Other Systems

The resource system integrates with:

- **Upgrade System** - Upgrades affect resource generation rates
- **Achievement System** - Resource milestones trigger achievements
- **UI System** - Resource changes update the UI in real-time

## Best Practices

When working with the resource system:

1. Always use the ResourceManager API to modify resources
2. Update resource generation rates through the proper channels
3. Validate resource costs before attempting to spend resources
4. Ensure resource caps are properly applied