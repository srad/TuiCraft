# TuiCraft

A terminal-based 2D Minecraft clone built in Rust using `ratatui` and an Entity Component System (`hecs`).

## How to Play

### Singleplayer
Because the client has a built-in local server, starting a single-player game is as easy as running the client crate:
```powershell
cargo run -p client
```
1. Use the **Up/Down Arrow keys** and **Enter** to select `Singleplayer`.
2. Select `Create New World`, type a name, and press **Enter**.
3. You are now in the game! The world will automatically generate and save chunks to the `./saves/<world_name>` folder.

### Multiplayer
To host a multiplayer game, you need to run the standalone server in one terminal, and have clients connect to it.

**1. Start the Server:**
```powershell
cargo run -p server
```
*The server runs locally on `127.0.0.1:25565` by default.*

**2. Connect a Client:**
Open a new terminal and run:
```powershell
cargo run -p client
```
Navigate to `Multiplayer` -> Type `127.0.0.1:25565` (or leave it blank for the default) -> Press **Enter**.

## Default Controls
You can change these at any time by going to `Settings` in the Main Menu!

- **Arrow Keys:** Move Left, Right, Up, Down.
- **Spacebar:** Mine block (interact).
- **'p' Key:** Place block (interact).
- **ESC:** Pause Menu (to safely save and quit).
# TuiCraft
