!! WIP !!

# Building

The building process is standard but you must put a copy of `Assets/Private/` into `</build folder>/Atlantic-Right-Whale-Simulation_Data/`.

# Debugging

There is a debugging parameter `stateDebug` on the script `StateManagerUI.cs` which can be set to ON or OFF in the editor. It is worth noting that at this point this script is not a singleton and does not survive between scenes so the parameter's value is scene-specific.