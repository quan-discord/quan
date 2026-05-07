# <img src="https://media.discordapp.net/attachments/1229131868495020083/1501698459303153694/i_m_pid_477c_76_119_1108x1108bc_ffffffar_1x1o_landscapepm_4s_630q_90.png?ex=69fd052c&is=69fbb3ac&hm=21614b552e5c0cad91fae8429d43f1126b7c8cf0e3ee703772e74cf15387ffd2&=&format=webp&quality=lossless" width="50" height="50" align="center"> Quan
> A powerful, modular Discord bot built with discord.py for minecraft servers.
![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![Discord](https://img.shields.io/badge/Discord-Pycord-green.svg)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-green.svg)
---
## 📋 Table of Contents
- [Features](#-features)
- [Commands](#-commands)
  - [Events](#-events)
  - [Tournaments](#-tournaments)
  - [Verification](#-verification)
  - [Tickets](#-tickets)
  - [Server Status](#-server-status)
  - [Command Management](#-command-management)
  - [Embed Builder](#-embed-builder)
  - [Changelog](#-changelog)
- [Configuration](#-configuration)
- [Support](#-support)
---
## ✨ Features
- **Events** - Create and announce server events with customizable details
- **Tournaments** - Host tournaments with automatic mention notifications
- **Verification System** - Two verification modes (Easy & Strict) to verify server members
- **Ticket System** - Three ticket types (Low Profile, High Profile, Regular) with persistent panels
- **Server Status** - Real-time game server status tracking with player counts
- **Command Management** - Enable/disable commands per server for customization
- **Embed Builder** - Create and preview embeds before sending them
- **Changelog System** - Manage and display server updates
- **Auto Role** - Automatic role assignment on member join
- **Custom Prefixes** - Per-guild configurable command prefixes
---
## 📌 Commands
### Prefix: `,`
> Default prefix. Use `@Quan` to get the prefix in any server.
---
### 🏆 Events
Create and announce server events with customizable details. Perfect for announcing 2v2 fights, community events, or any special occasions.
#### Flags
| Flag | Required | Description |
|------|----------|-------------|
| `--title` | Yes | Event title |
| `--server` | Yes | Server name |
| `--channel` | No | Channel to post in (defaults to current channel) |
| `--time` | No | Event time |
| `--prize` | No | Prize for the event |
| `--mention` | No | Use `everyone` to mention everyone, or mention a role |
| `--emoji` | No | Custom emoji for the event title (default: ➕) |
#### Command
```
,event (flags)
```
#### Example Usage
**Creating a basic event:**
```
,event --title 2v2 Fireball Fight --server NA Classic Practice (na.test.ac)
```
**Creating an event with all flags:**
```
,event --title 2v2 Fireball Fight --channel #events --server NA Classic Practice (na.test.ac) --time @time --prize ACE /disguise --mention everyone --emoji 🔥
```
<img width="1035" height="302" alt="image" src="https://github.com/user-attachments/assets/25032031-ae22-426f-a4ff-2377f7429006" />

---
### 🎮 Tournaments
Host tournaments with automatic mention notifications. Tournament announcements are automatically sent to the specified channel.
#### Flags
| Flag | Required | Description |
|------|----------|-------------|
| `--title` | Yes | Tournament title |
| `--server` | Yes | Server name |
| `--channel` | No | Channel to post in (defaults to current channel) |
| `--time` | No | Tournament time |
| `--prize` | No | Prize for the tournament |
| `--mention` | Yes | Set to `true` to mention everyone, `false` to disable |
| `--emoji` | No | Custom emoji for the tournament title (default: ⚔️) |
#### Command
```
,tournament (flags)
```
#### Example Usage
**Creating a tournament with mention:**
```
,tournament --title 2v2 Fireball Fight --server NA Classic Practice (na.test.ac) --time @time --prize ACE /disguise --mention true
```
**Creating a tournament without mention:**
```
,tournament --title 2v2 Fireball Fight --server NA Classic Practice (na.test.ac) --prize 10k --mention false
```
<img width="1102" height="301" alt="image" src="https://github.com/user-attachments/assets/96d9a544-324d-4d00-b92c-00d5d7028567" />

---
### 🔐 Verification
The verification system helps you ensure members are legitimate before granting access to your server.
#### Modes
| Mode | Description |
|------|-------------|
| **Easy** | Members click a button to instantly verify and receive the verified role |
| **Strict** | Members click a button, open a browser verification page, and receive the role upon successful verification |
#### Setup Command
```
,verification setup #channel @VerifiedRole
```
> Sets up the verification panel in the specified channel with the given verified role.
![Verification Setup](https://github.com/user-attachments/assets/cec4dd6b-1039-44fc-86a5-3dc19ce1aa8e)
#### Verification Subcommands
| Command | Description |
|---------|-------------|
| `,verification setup #channel @role` | Set up the verification panel |
| `,verification enable` | Enable verification for the server |
| `,verification disable` | Disable verification for the server |
| `,verification mode easy\|strict` | Set the verification mode |
| `,verification cooldown(seconds>` | Set the cooldown between verifications (10-3600s) |
| `,verification role @role` | Change the verified role |
| `,verification panel` | Resend the verification panel message |
| `,verification status` | View current verification settings |
#### Example Usage
**Setting up verification:**
```
,verification setup #verify @Verified
```
![Verification Setup](https://github.com/user-attachments/assets/cec4dd6b-1039-44fc-86a5-3dc19ce1aa8e)

**Changing to strict mode:**
```
,verification mode strict
```
![Verification Mode](https://github.com/user-attachments/assets/51b212e2-5a07-49c7-a456-60ab2ecb2bd0)

**Setting cooldown to 5 minutes (300 seconds):**
```
,verification cooldown 300
```
![Verification Cooldown](https://github.com/user-attachments/assets/b97eb027-9834-4b11-bf4b-a5beac9612e2)

**Viewing status:**
```
,verification status
```
![Verification Status](https://github.com/user-attachments/assets/dd9b3574-a575-42ee-9c7e-dca76a43ad1b)

---
### 🎫 Tickets
A complete ticketing system with three tiers to handle different priority support requests.
#### Ticket Types
| Type | Use Case | Color |
|------|----------|-------|
| **Regular** | General support requests | Green |
| **Low Profile** | Bug reports, minor issues | Purple |
| **High Profile** | Staff reports, urgent matters | Gold |
#### Setup Command
```
,ticket setup --type regular --channel #tickets --category #Support --roles @Support
```
> Creates a ticket panel with the specified configuration.
#### Ticket Subcommands
| Command | Description |
|---------|-------------|
| `,ticket setup [flags]` | Set up a ticket panel |
| `,ticket enable [type]` | Enable ticket system (regular/low-profile/high-profile/all) |
| `,ticket disable [type]` | Disable ticket system |
#### Example Usage
**Setting up regular tickets:**
```
,ticket setup --type regular --channel #support --category #Tickets --roles @Support
```
![Ticket Setup](https://github.com/user-attachments/assets/b1037b55-f722-4390-bc37-8c2c399a8419)
**Setting up high-profile tickets:**
```
,ticket setup --type high-profile --channel #urgent --category #VIP-Tickets --roles @Admin
```
![High Profile Ticket Setup](https://github.com/user-attachments/assets/dd9691c8-3099-4119-834d-e1f953bf1940)
**Enabling all ticket types:**
```
,ticket enable all
```
![Ticket Enable](https://github.com/user-attachments/assets/443b860f-b5c2-4f27-99ff-e34480a45a3d)
---
### 🖥️ Server Status
Display real-time game server status directly in your Discord server. 
#### Server Types
| Type | Description |
|------|-------------|
| **Java** | Standard Java edition servers |
| **Bedrock** | Minecraft Bedrock edition servers |
#### Setup Commands
| Command | Description |
|---------|-------------|
| `,status enable` | Enable server status tracking |
| `,status disable` | Disable server status tracking |
| `,status bedrock` | Set server type to Bedrock |
| `,status java` | Set server type to Java |
| `,status channel set #channel` | Set the status display channel |
| `,status channel remove` | Remove the status channel |
| `,status channel address (ip)` | Set the server IP address |
#### Example Usage
**Enabling server status:**
```
,status enable
```
<img width="612" height="176" alt="image" src="https://github.com/user-attachments/assets/96db8ee3-d6cc-42b4-b425-fd1cfa65f91c" />

**Setting the server IP:**
```
,status channel address play.example.com
```
<img width="603" height="154" alt="image" src="https://github.com/user-attachments/assets/81d00ee3-4932-402b-9d0e-97bf55053d6a" />

**Setting Bedrock mode:**
```
,status bedrock
```
<img width="451" height="161" alt="image" src="https://github.com/user-attachments/assets/733eadf7-971f-4e04-9bc2-aae984c29a7b" />

**Setting the display channel:**
```
,status channel set (channel id)
```
<img width="528" height="162" alt="image" src="https://github.com/user-attachments/assets/47a3f775-5015-48fd-a949-cc14dc8cb19e" />

---
### ℹ️ Server Info
Set and display your server's information channels. Admins can set the server details, and members can view them using simple commands.
#### Setup Commands (Admin Only)
| Command | Description |
|---------|-------------|
| `,info ip(server ip)` | Set the server IP address |
| `,info owner(owner)` | Set the server owner name |
| `,info store(store url)` | Set the server store/shop URL |
| `,info twitter(twitter)` | Set the server Twitter/X link |
| `,info youtube(youtube)` | Set the server YouTube channel |
| `,info teamspeak(teamspeak)` | Set the server Teamspeak address |
| `,info namemc(namemc)` | Set the server NameMC profile |
#### Example Usage
**Setting the server IP:**
```
,info ip play.quan.club
```
<img width="454" height="163" alt="image" src="https://github.com/user-attachments/assets/5a0295c0-ecbf-4bd8-9b9e-79ff384c7b0d" />

**Setting the server owner:**
```
,info owner McDonaldsEnergy
```
<img width="540" height="161" alt="image" src="https://github.com/user-attachments/assets/be59a53e-b47e-4fbe-b175-84b82ff2f48b" />

**Setting the server store:**
```
,info store store.quan.club
```
<img width="511" height="163" alt="image" src="https://github.com/user-attachments/assets/b0001502-3845-4721-84de-bebeadad33d8" />

**Setting social media links:**
```
,info twitter quan.club
,info youtube youtube.com/quan
,info teamspeak quan.ts
,info namemc namemc.com/quan
```
---

### ⚙️ Command Management
Enable or disable specific commands per server. This is great for customization - Server A might not want polls but Server B loves them.
#### Command Subcommands
| Command | Description |
|---------|-------------|
| `,command disable(command)` | Disable a command for this server |
| `,command enable(command)` | Re-enable a previously disabled command |
#### Example Usage
**Disabling the poll command:**
```
,command disable poll
```
<img width="536" height="154" alt="image" src="https://github.com/user-attachments/assets/e6040e6e-29fa-443e-901f-1be6a46e0e84" />

**Re-enabling a command:**
```
,command enable poll
```
<img width="531" height="164" alt="image" src="https://github.com/user-attachments/assets/0cad200e-4c97-4eac-9db9-9f45fd481315" />

> **Note:** Some system commands like `command`, `prefix`, and core bot commands cannot be disabled.
---
### 🎨 Embed Builder
Create and preview embeds before sending them to your server. Perfect for announcements, info panels, or any custom embed.
#### Embed Commands
| Command | Description |
|---------|-------------|
| `,sendembed #channel (embed code)` | Send an embed directly to a channel |
| `,editembed(message link) (embed code)` | Edit an existing embed you created |
| `,embedcode(message link)` | Copy an existing embed's code for reuse |
#### Embed Code Syntax
```
{title: Your Title}
{description: Your description text}
{color: #ff0000}
{footer: Footer text}
{thumbnail: https://image-url.png}
{image: https://image-url.png}
{url: https://example.com}
{timestamp}
{author: Name | IconURL | URL}
{field: Field Title | Field Value | inline}
```
> **Note:** Use `\n` for newlines in text fields. Fields can be inline (true) or block (false).
#### Example Usage
**Creating a simple embed:**
```
,sendembed #gen {embed}$v{title: Hello World}$v{description: This is a test embed}$v{color: #5865F2}
Note: If you're having problems figuring out how to build an embed, use https://tools.bleed.bot/embed
```
<img width="859" height="187" alt="image" src="https://github.com/user-attachments/assets/1ede5f1b-c2eb-40f8-b4dc-30dffbbe1e32" />

**Copying an existing embed's code:**
```
,embedcode https://discord.com/channels/.../.../...
```
<img width="633" height="213" alt="image" src="https://github.com/user-attachments/assets/57a33c51-64b5-4226-bdb7-5b5cbfab764c" />

---
### 📝 Changelog
Keep your server members informed about the latest updates and changes. Create changelogs that can be updated over time.
#### Changelog Subcommands
| Command | Description |
|---------|-------------|
| `,changelog enable` | Enable the changelog system |
| `,changelog disable` | Disable the changelog system |
| `,changelog set #channel` | Set the changelog channel |
| `,changelog reset` | Reset changelog settings |
| `,changelog send (message)` | Send the initial changelog message |
| `,changelog add (entry)` | Add a new entry to the changelog |
| `,changelog remove (entry_number)` | Remove an entry from the changelog |
#### Example Usage
**Enabling and setting up the changelog:**
```
,changelog enable
,changelog set #changelog
,changelog send Initial changelog for our server!
```
<img width="632" height="576" alt="image" src="https://github.com/user-attachments/assets/ac2640a4-8145-4b08-8abf-0b8d02d6e126" />

<img width="453" height="422" alt="image" src="https://github.com/user-attachments/assets/a39e28f3-2709-4aff-a71d-d994b2ab548d" />

**Adding a new entry:**
```
,changelog add Added new verification system
```
<img width="478" height="305" alt="image" src="https://github.com/user-attachments/assets/8ad08bb3-1bba-4863-ae28-5feac8447bfb" />

**Removing an entry:**
```
,changelog remove 2
```
https://github.com/user-attachments/assets/9f6563c1-8f35-4702-a811-4c85b6820bc3

---
## ⚙️ Configuration
### Verification Configuration
```markdown
Mode: easy (click button → instant verify) OR strict (browser verification)
Cooldown: 10-3600 seconds (default: 300)
Role: Any role you choose (recommended: managed role with limited permissions)
```
### Ticket Configuration
```markdown
Types: regular | low-profile | high-profile
Channel: Where the panel will be posted
Category: Where new tickets will be created
Roles: Staff roles that can access tickets (optional)
```
### Server Status Configuration
```markdown
Types: java | bedrock
Channel: Where the status will be displayed
IP: Server address (can include port)
```
---
## 📞 Support
If you encounter any issues or have questions:
- **Discord**: [Join our support server](https://discord.gg/JswK8pmeVG)
- **Issues**: Join our support server above and open a ticket in the #report-bugs channel Make sure to include:
> Steps to reproduce the issue,
> Expected behavior,
> Actual behavior,
> Error codes (if applicable)
---
<div align="center">
**Made with ❤️ by** [@wattsmadepluto](https://github.com/wattsmadepluto)
</div>
