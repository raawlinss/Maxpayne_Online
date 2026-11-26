<p align="center">
  <img src="assets/paynelan.svg" width="100%" alt="PayneLAN — Multiplayer for Max Payne">
  <img src="assets/max-payne.jpg" width="100%" alt="Max Payne's original black-and-white wall artwork">
</p>

<p align="center">
  <a href="#installation"><strong>Installation</strong></a>
  &nbsp; / &nbsp;
  <a href="#play-together"><strong>Multiplayer</strong></a>
  &nbsp; / &nbsp;
  <a href="#f6"><strong>F6</strong></a>
  &nbsp; / &nbsp;
  <a href="#f7"><strong>F7</strong></a>
  &nbsp; / &nbsp;
  <a href="#reconnecting"><strong>Reconnecting</strong></a>
  &nbsp; / &nbsp;
  <a href="https://www.youtube.com/watch?v=zQI2t7wiH2Q"><strong>Watch gameplay</strong></a>
</p>

<br>

PayneLAN brings multiplayer to Max Payne. Start the game, host a room and invite your friends through the F6 menu. Play on your local network or connect over the internet with Radmin VPN.

<a name="installation"></a>

## Installation

Each player needs **Max Payne for Windows** and the **same PayneLAN test package**.

1. **Close the game.** Back up any existing `d3d8.dll`, `dinput.dll`, `PayneLAN.exe` and `PayneLAN/session.ini` files in your game folder.
2. **Extract the ZIP into the game folder.** Place `PayneLAN.exe` beside `maxpayne.exe`.
3. **Launch PayneLAN.exe.** The game starts in windowed mode.
4. **Press F6.** Use the PayneLAN menu to host or join a room.

<details>
<summary><strong>Check the folder layout</strong></summary>

```text
Max Payne/
├── maxpayne.exe
├── PayneLAN.exe
├── d3d8.dll
├── dinput.dll
└── PayneLAN/
    └── session.ini
```

Keep the package's `licenses`, `README-TR.txt`, `THIRD_PARTY.txt` and `SHA256SUMS.txt` files together with the installation.

</details>

<a name="play-together"></a>

## Play together

**On the same Wi-Fi or Ethernet network**, connect directly through the room list or the host's local IPv4 address.

**On different networks**, use VPN (like Radmin) to put everyone on the same virtual LAN before joining the game.

<details>
<summary><strong>Set up Radmin VPN for online play</strong></summary>

1. Install **Radmin VPN** on each player's computer.
2. The host selects **Create network**, chooses a network name and password, and shares them with the other players.
3. Everyone else selects **Join network** and enters the same name and password.
4. Keep Radmin VPN running while you play. In PayneLAN, use the host's **IPv4 address shown in Radmin VPN** in the **DIRECT IP** field, then press <kbd>Enter</kbd>.

Download and setup instructions are available from the official site. [Radmin VPN](https://www.radmin-vpn.com/), [connection guide](https://www.radmin-vpn.com/help/).

</details>

Once everyone is connected to the same network, choose a host and start the session.

| Hosting a room | Joining a room |
| :--- | :--- |
| **01** Load a chapter or saved game. | **01** Launch `PayneLAN.exe`. |
| **02** Open <kbd>F6</kbd> and click **HOST ROOM** or press <kbd>H</kbd>. | **02** Open <kbd>F6</kbd> and select the host's room. |
| **03** Keep the game open while your friends connect. | **03** Click **JOIN** or press <kbd>Enter</kbd>. |

<details>
<summary><strong>The room is missing from the list</strong></summary>

Press <kbd>R</kbd> to refresh. If the room still does not appear, enter the host's local or Radmin VPN IPv4 address in **DIRECT IP** and press <kbd>Enter</kbd>.

An address can include the port, as in this local-network example.

```text
192.168.1.10:28140
```

Replace the example IP with the host's address. The default port is **UDP 28140**.

</details>

<a name="f6"></a>

## F6 · Rooms and connection

Press <kbd>F6</kbd> to open or close the multiplayer menu. It contains the room list, connection status and player name settings.

| Menu action | Key | Function |
| :--- | :---: | :--- |
| **HOST ROOM** | <kbd>H</kbd> | Host a session in the chapter you have loaded. |
| **JOIN** | <kbd>Enter</kbd> | Join the selected room or the address in DIRECT IP. |
| **REFRESH** | <kbd>R</kbd> | Refresh the room list. |
| **DISCONNECT** | <kbd>X</kbd> | Leave the current session. |
| **Select a room** | <kbd>↑</kbd> <kbd>↓</kbd> | Move through the room list. |
| **Close the menu** | <kbd>Esc</kbd> | Return to the game. |

To change your name, click **NAME**, type your name and choose **SAVE** or press <kbd>Enter</kbd>. Names support English letters, numbers, spaces, `_` and `-`.

<a name="f7"></a>

## F7 · Assists

Open **ASSISTS** with <kbd>F7</kbd>. Click an option to switch it **ON** or **OFF**.

| Option | Effect |
| :--- | :--- |
| **INVULNERABILITY** | Prevents damage to your character. |
| **INFINITE AMMO** | Keeps reserve ammunition from being consumed. |
| **NO RELOAD** | Replaces fired rounds in the magazine using reserve ammunition. |
| **UNLIMITED BULLET TIME** | Keeps your Bullet Time meter full. |

Assists apply to **your own character** and reset when the game closes. **TURN ALL OFF** disables every assist. Press <kbd>F7</kbd> or <kbd>Esc</kbd> to close the menu.

<details>
<summary><strong>Using No Reload with Infinite Ammo</strong></summary>

**No Reload** draws from your reserve ammunition. Turn on **Infinite Ammo** as well to keep the reserve from running down.

</details>

<details>
<summary><strong>An option is marked LOCKED</strong></summary>

That option could not be enabled for the running game version. You can use the options the menu shows as available.

</details>

<a name="reconnecting"></a>

## Reconnecting after a bug

If a player appears frozen, an animation gets stuck or the session falls out of sync, try leaving and rejoining the host's room.

1. Open <kbd>F6</kbd> and click **DISCONNECT** or press <kbd>X</kbd>.
2. Wait until the menu shows that you are disconnected.
3. Press <kbd>R</kbd>, select the host's room and click **JOIN** or press <kbd>Enter</kbd>. You can also reconnect through **DIRECT IP**.
4. Let the connection and chapter loading finish before resuming play.

The host should keep the room open while guests reconnect. If the host also needs to restart the session, reopen it with **HOST ROOM**, then have everyone join again.

<details>
<summary><strong>The problem continues after reconnecting</strong></summary>

Close the affected player's game and launch `PayneLAN.exe` again. Check that everyone is using the same package and that your local network or Radmin VPN connection is still active, then rejoin the host.

</details>

<br>

---

<p align="center">
  <img src="assets/max-payne.png" width="184" alt="Max Payne holding two pistols">
</p>

<p align="center">
  <a href="#installation">Back to installation</a>
  &nbsp; / &nbsp;
  <a href="https://www.youtube.com/watch?v=zQI2t7wiH2Q">Gameplay video</a>
  &nbsp; / &nbsp;
  <a href="https://store.steampowered.com/app/12140/Max_Payne/">Max Payne artwork · Steam</a>
</p>
