# Idle Game
## Developer Specification Document
**Version 1.2 | February 25, 2025**

## Table of Contents
1. [Introduction](#introduction)
2. [Requirements](#requirements)
3. [Architecture Choices](#architecture-choices)
4. [Data Handling Details](#data-handling-details)
5. [Game Content Details](#game-content-details)
6. [Future Development](#future-development)

## Introduction

### Project Overview
A semi-idle game that allows players to build resources and progress through various stages of development. The game features a clean, minimal aesthetic with a simplified visual style similar to Cookie Clicker or Rusty's Retirement, designed to run in a small window on a player's monitor.

### Purpose
To create an engaging game that combines idle mechanics with active decision-making, providing an entertaining experience with strategic depth and meaningful progression.

### Scope
- A browser-based game that can run in a small window
- Semi-idle gameplay that progresses when the player is away but requires active involvement for optimal results
- Focus on building community resources as the central mechanic
- Progressive development from individual action to organized systems
- Humorous tone that makes serious concepts accessible
- Educational elements that introduce players to community organizing principles

### Target Audience
- Players interested in idle/incremental games
- Individuals interested in community building and social change
- Casual gamers who enjoy games they can check in on periodically
- Players who appreciate games with social commentary

## Requirements

### Functional Requirements

#### Core Gameplay Loop
1. **Resource Generation**
   - Players accumulate community resources through various activities and structures
   - Secondary resources include solidarity, community trust, and direct action points
   - Resources continue to generate while the player is away, but at a reduced rate
   - Resource generation rates should scale with player progression

2. **Building and Development**
   - Players construct and upgrade various structures that support the community
   - Each structure provides unique benefits and resource generation
   - Structures visually transform as they are upgraded, showing progress
   - Buildings have maintenance costs that must be balanced with their benefits

3. **Organizing Activities**
   - Players actively assign organizers to different tasks
   - Tasks include outreach, community education, mutual aid, and direct action
   - Tasks have varying completion times, resource costs, and rewards
   - Some tasks unlock new game features or structures

4. **Opposition System**
   - The game features escalating opposition from external forces
   - Opposition includes systemic pressure, division, apathy, and recuperation
   - Players must develop counter-strategies to overcome these obstacles
   - Opposition strength scales with player progress and becomes more sophisticated

5. **Decision System**
   - Players face strategic choices between different approaches
   - Decisions about acceptable tactics that might alienate potential allies
   - Choices have both immediate and long-term consequences for the movement
   - No single "correct" path - all choices involve trade-offs

6. **Progression System**
   - The game subtly progresses through different stages of community development
   - Early game focuses on organizing and education
   - Mid-game introduces direct action and resistance
   - Late game includes system transformation and autonomy
   - Progress is marked by unlockable content and visual changes

7. **Event System**
   - Random and triggered events that require player response
   - Events can provide opportunities or create challenges
   - Some events are based on historical community movements
   - Event frequency and type should vary based on game stage

8. **Achievement System**
   - Unlockable achievements for reaching milestones
   - Secret achievements for discovering alternative strategies
   - Achievements provide permanent bonuses to resource generation
   - Achievement display that shows progress in the community development

### Non-Functional Requirements

1. **Performance**
   - Game must run smoothly in a small browser window (minimum 400x600 pixels)
   - Minimal resource usage to allow background running (maximum 5% CPU usage when idle)
   - Efficient calculation of idle progression (handling up to 7 days of offline progress)
   - Maximum initial load time of 3 seconds on standard broadband connection
   - Consistent tick rate and game loop timing

2. **User Experience**
   - Clean, intuitive interface with minimal clutter
   - Visual feedback for all player actions
   - Clear indication of current objectives and progress
   - Tooltips and help text to explain concepts and mechanics
   - Color-coded resource indicators for quick status assessment
   - Consistent iconography for similar actions and resources
   - Developer debug tools for testing and balancing

3. **Accessibility**
   - Color-blind friendly design with multiple color schemes
   - Adjustable text size (minimum 12pt, scalable to 24pt)
   - Keyboard shortcuts for common actions
   - Screen reader compatibility for all game text
   - Option to reduce animations for users with motion sensitivity

4. **Educational Value**
   - Accurate representation of community organizing concepts
   - Educational tooltips explaining real-world parallels
   - References to historical social movements and actions
   - In-game encyclopedia of community building concepts

5. **Modularity**
   - Codebase structured to allow easy addition of new content
   - Component-based design for UI elements
   - Data-driven design for game entities and events
   - Clear separation of game logic and presentation

## Architecture Choices

### System Architecture
The game uses a client-side architecture with:
- Front-end UI layer for rendering and user interaction
- Game logic layer for mechanics and calculations
- Data persistence layer (localStorage or IndexedDB) for saving progress
- Event system for managing game events and player responses
- Resource management system for tracking and updating resources
- Structure management system for building and upgrading
- Task management system for assigning and completing activities
- Debug system for monitoring and testing during development

### Technology Stack
- **Frontend**: HTML5, CSS3, JavaScript/TypeScript
- **Framework**: React for component-based development
- **State Management**: Redux for centralized game state
- **Graphics**: SVG for scalable graphics with minimal file size
- **Storage**: localStorage for basic saves, IndexedDB for larger save files
- **Build Tools**: Webpack, Babel, ESLint
- **Package Management**: npm or yarn
- **Testing**: Jest for unit tests, React Testing Library for component tests

### Design Patterns
- **Observer Pattern**: For event handling and UI updates
- **Factory Pattern**: For creating game entities (structures, tasks, events)
- **Strategy Pattern**: For implementing different AI behaviors for opposition
- **Command Pattern**: For handling user inputs and actions
- **Singleton Pattern**: For global game state management and system managers
- **Decorator Pattern**: For applying upgrades and modifiers to game entities
- **Pub/Sub Pattern**: For communication between game systems

## Data Handling Details

### Data Models

#### Core Entities
1. **Resources**
   ```typescript
   interface Resource {
     id: string;                  // Unique identifier
     name: string;                // Display name
     description: string;         // Description and function
     amount: number;              // Current amount
     maxAmount: number;           // Maximum storage capacity
     baseGeneration: number;      // Base generation per second
     currentGeneration: number;   // Current modified generation rate
     unlocked: boolean;           // Whether visible to player
     category: ResourceCategory;  // Grouping for UI
     icon: string;                // UI representation
     modifiers: Modifier[];       // Applied effects
   }
   
   enum ResourceCategory {
     PRIMARY,
     SOCIAL,
     MATERIAL,
     IDEOLOGICAL
   }
   ```

2. **Buildings/Structures**
   ```typescript
   interface Structure {
     id: string;                          // Unique identifier
     name: string;                        // Display name
     description: string;                 // Description and function
     flavorText: string;                  // Thematic description
     level: number;                       // Current upgrade level
     maxLevel: number;                    // Maximum possible level
     baseCost: Record<string, number>;    // Base resources needed
     scalingFactor: number;               // Cost increase per level
     baseProduction: Record<string, number>; // Base resource generation
     currentProduction: Record<string, number>; // Current modified production
     unlockRequirements: Requirement[];   // Conditions to appear
     unlocked: boolean;                   // Whether visible to player
     purchased: boolean;                  // Whether owned by player
     workers: number;                     // Assigned organizers
     maxWorkers: number;                  // Maximum organizers
     efficiency: number;                  // Production multiplier
     upgradeEffects: UpgradeEffect[];     // Effects of upgrading
     category: StructureCategory;         // Grouping for UI
     icon: string;                        // UI representation
     modifiers: Modifier[];               // Applied effects
   }
   ```

3. **Events**
   ```typescript
   interface Event {
     id: string;                   // Unique identifier
     title: string;                // Display name
     description: string;          // Situation description
     backgroundInfo: string;       // Educational context
     triggerRequirements: Requirement[]; // Conditions to appear
     options: EventOption[];       // Possible responses
     triggered: boolean;           // Whether shown to player
     resolved: boolean;            // Whether completed
     category: EventCategory;      // Grouping for tracking
     urgency: EventUrgency;        // UI priority
     timeLimit: number;            // Seconds until auto-resolution
     icon: string;                 // UI representation
   }
   
   enum EventCategory {
     OPPORTUNITY,
     CRISIS,
     STORY,
     RANDOM
   }
   ```

### Data Storage
- **Primary Storage**: Browser localStorage (for game state up to 5MB)
- **Extended Storage**: IndexedDB (for larger save files and backup)
- **Storage Format**: JSON with compression for large states
- **Versioned Saves**: Include version number for backward compatibility
- **Autosave**: Every 60 seconds during active play
- **Manual Save**: On-demand saving option
- **Export/Import**: Save data as downloadable JSON file

## Game Content Details

### Resources
1. **Primary Resource**: 
   - **Community Power**: The core resource representing the movement's ability to create change

2. **Secondary Resources**:
   - **Solidarity**: Represents unity among community members
   - **Community Trust**: Represents the community's faith in the movement
   - **Direct Action Points**: Used for more confrontational tactics
   - **Education Level**: Impacts the effectiveness of organizing attempts
   - **Material Resources**: Physical goods and supplies for sustaining the movement

3. **Hidden Resources**:
   - **Opposition Awareness**: How much attention authorities are paying (not directly visible to player)
   - **Public Opinion**: General sentiment toward the movement (revealed through events)
   - **Infiltration Level**: Degree to which the movement has been compromised (revealed through events)

### Structures
1. **Early Game**:
   - **Community Center**: Gathering place that generates solidarity
   - **Organization Office**: Generates community power
   - **Alternative Media Outlet**: Counters mainstream messaging
   - **Mutual Aid Network**: Provides material resources
   - **Study Group**: Increases education level

2. **Mid Game**:
   - **Worker Cooperative**: Self-managed workplace that generates resources
   - **Neighborhood Assembly**: Democratic decision-making body
   - **People's Kitchen**: Provides food and builds community
   - **Free School**: Higher-level education programming
   - **Legal Aid Collective**: Helps with legal opposition

3. **Late Game**:
   - **Action Headquarters**: Coordinates mass action
   - **Community Council**: Decision-making body for the movement
   - **Autonomous Zone**: Self-governed area
   - **People's Defense Committee**: Protects the community
   - **Alternative Economic System**: Creates new economic structures

### Activities/Tasks
1. **Early Game**:
   - **Distribute Flyers**: Spreads awareness
   - **Host Community Meetings**: Builds solidarity
   - **Workplace Organizing**: Identifies labor issues
   - **Mutual Aid Projects**: Addresses community needs
   - **Educational Workshops**: Increases education level

2. **Mid Game**:
   - **Coordinate Actions**: Mobilizes the community
   - **Establish Cooperatives**: Creates alternative workplaces
   - **Build Alternative Institutions**: Creates parallel structures
   - **Counter Misinformation**: Combats false narratives
   - **Community Defense Training**: Prepares for challenges

3. **Late Game**:
   - **Mass Action Organization**: Prepares for large-scale mobilization
   - **Workplace Transformation**: Workers transform workplaces
   - **Critical Infrastructure Development**: Builds key resources
   - **Establish Community Governance**: Creates new decision-making bodies
   - **System Replacement Projects**: Builds alternatives to current systems

## Future Development

### Roadmap
1. **Phase 1 (Post-Launch)**: 
   - Bug fixes and balance adjustments
   - Additional events and buildings
   - Quality of life improvements

2. **Phase 2 (3 Months Post-Launch)**:
   - New game mode: Historical Scenarios
   - Advanced strategy options
   - Visual improvements and animations

3. **Phase 3 (6 Months Post-Launch)**:
   - Mobile version
   - Community-contributed events
   - Extended late-game content

4. **Phase 4 (1 Year Post-Launch)**:
   - New game mode: International Solidarity
   - Expanded narrative elements
   - Additional victory paths

## Navigation

- [Back to Specifications](Specifications)
- [Back to Home](Home)