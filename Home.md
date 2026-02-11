# Military Strategic System (MSS)

**MSS** is an open-source tactical system for the *ComputerCraft* (Minecraft) mod. It allows for the coordination of player actions, task distribution, and secure communication within squads.

Perfect for RP servers, Factions wars, and organized team games.

## Key Features
* **Centralized DB:** A single server stores data for all soldiers. No passwords stored in local files.
* **Role Separation:** Distinct interfaces for Commanders (strategy) and Soldiers (quick commands).
* **Frequency Isolation:** Squads (e.g., Alpha and Bravo) cannot see each other's messages, but commanders can communicate via a secure channel.
* **Encryption:** All packets are transmitted via a hidden protocol.

## Components
### 📡 Server Side
* **[Central Core](Server-Manual)**: The system's core. Handles routing, account storage, and squad registration.

### 📱 Clients
* **[Commander Terminal](Commander-Manual)**: Officer's tablet. Allows issuing orders, changing the combat objective, and messaging the global channel.
* **[Field PDA](Soldier-Manual)**: Soldier's PDA. Simplified interface with large buttons for one-click reports (Enemy, Medic, Clear).

### 🛠 Utilities
* **[Utilities](Utilities)**: GPS trackers, encrypted floppies, and auto-installers.

## Quick Start
soon