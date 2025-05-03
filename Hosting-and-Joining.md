***

# Joining

## Join by IP address

![join1](https://user-images.githubusercontent.com/50672801/167404644-d2e519f7-c1b8-42d0-a186-3c2485ffbf89.jpg)

1. From the main menu, click on "Multiplayer"
2. Select "Join Game"
3. Enter the host's IP address or hostname:
- For local network: Use the host's local IP (e.g., 192.168.1.x)
- For internet: Use the host's public IP or VPN address
- For same computer: Use "127.0.0.1" or "localhost"
- If the port is not specified, it will use the default port of 8469.  
4. Enter password if required
5. Click "Join Game"
- When first joining the game, it will show the lobby where you can select the starting planet.
- When there is existing player data in server, you will spawn at the last recorded position.

## Join by Discord rich presence

This option requires Host to have either **public IP** or **Ngrok address** for client to connect.  
You can accept an invitation from the Host, or send the Host a request to join the game. See [discord rich presence](https://support.discord.com/hc/en-us/articles/7931156448919-Activity-Status-Recent-Activity) for more info.

**In order to send invites the host must go to Discord's User Settings -> Activity Status and make sure `Display current activity as a status message.` is turned on.**

![send invite to clients](https://user-images.githubusercontent.com/50672801/167411418-8b1ddf8b-2be6-4048-a0f4-a0843085cdb0.jpg)
![send join request to host](https://user-images.githubusercontent.com/50672801/167413949-c0544d56-d80e-478a-a0cc-9d486c4b29c0.jpg) 

# Hosting

![image](https://github.com/user-attachments/assets/424df575-703e-4a38-acbc-20a020f4f8b0)  

Nebula uses direct IP connection with TCP using port 8469.  
To get the host address, open chat (`Alt+~`) and type `/info`.  
For more detail, check Network Connectivity Solutions sections below.  

## Option 1: Host a New Game
1. From the main menu, click on "Multiplayer"
2. Select "New Game (Host)"
3. Configure your galaxy settings as desired
4. Click "Start" to create and host your new game

## Option 2: Host an Existing Save
1. From the main menu, click on "Multiplayer"
2. Select "Load Game (Host)"
3. Choose your saved game from the list
4. The game will load and automatically start hosting

## Host Configuration Options
You can configure your server in the game settings:
- Go to Settings → Multiplayer → Network
- Set your preferred port (default: 8469)
- Enable/disable password protection
- ... and more


***

# Connection Troubleshooting
If you can't connect (could not reach server):

- Make sure host is in multiplayer mode (Nebula version in top-right, welcome message & chat enable).  
  If the host click 'Continue' in main menu, it will be the single player mode, NOT multiplayer mode.    
- [Ensure DSP is in the firewall whitelist for both host and client](https://support.microsoft.com/en-us/windows/risks-of-allowing-apps-through-windows-defender-firewall-654559af-3f54-3dcf-349f-71ccd90bcc5c)
- Verify the host has properly set up port forwarding or VPN

***

# Network Connectivity Solutions

To host the game, either Main Menu → Multiplayer → New Game (Host) or Load Game (Host). The other options to load game will lead to single-player mode game.  

When you enter multiplayer mode, you should see the Nebula version below game version on the button right corner, and a blue welcome message for the first time hosting/joining. The chat is only available in multiplayer mode. 
![image](https://github.com/user-attachments/assets/0f942cb6-2053-4ce5-ad57-1f92abfbb1a7)

Nebula uses listen server architecture, so the hosting player need to have an accessible IP address for clients to join.  
Nebula uses WebSocket (TCP) to transfer packets, with a default port of `8469`, which is configurable in the settings.  
Type `/info` in the in-game chat (open with `Alt + ~` by default) to see the port status reported by [ipify](https://www.ipify.org/).  
![info](https://github.com/user-attachments/assets/90180b9a-e44e-4d46-8dba-93b40a31b8df)  
The command will show multiple addresses (click to copy). Choose the address given different situations:  
- Local IP: If both Host and client are in the same LAN.
- IPv4 IP: If the port is opened (host is not behind NAT).  
- IPv6 IP: If the port is opened, and both host and client support IPv6.

If the status shows Unavailable, you can use different online port checkers to check the port status.  
If WAN ports are closed, you have to port forwarding or use [tunneling software](https://github.com/anderspitman/awesome-tunneling).  
Below are different solutions. For beginners, it's recommended to use [Radmin](#Radmin) or [Playit.gg](#playitgg).  

## (A) Port forwarding

This solution is good for lowering latency, but it's hard for beginners.  
[How to Port Forward – General Guide to Multiple Router Brands](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide/)  
If the router managing the NAT is accessible, you can do port-forwarding.  Once forwarded, check the port status using `/info` or an online port check tool. It should show `Port status: Open`.  
If your ISP uses CGNAT, then standard port forwarding won't work for you without you taking out a plan with your ISP to allow it. If this is the case you have no choice but to use other tunneling solutions.  
[How do I know if my router is behind CGNAT?](https://www.purevpn.com/blog/what-is-cgnat/#How_do_I_know_if_my_router_is_behind_CGNAT)  

### UPnP/NAT-PMP support

<details><summary>Click to expand</summary>  

`Enable UPnp/Pmp support` - When enabled, it will try to use [Open.NAT](https://github.com/lontivero/Open.NAT) to forward the port if your NAT devices support UPNP (Universal Plug & Play) or PMP (Port Mapping Protocol).  
  
![upnp-pmp](https://user-images.githubusercontent.com/50672801/168454976-cf7192fc-639f-4af4-aa7a-bb14240505d4.jpg)
</details>

## (B) Reverse proxy

Nebula has built-in [Ngrok](https://ngrok.com/) support ([Video guide](https://www.youtube.com/watch?v=FpbDUSNgHww)). Other options like FRP ([Fast Reverse Proxy](https://github.com/fatedier/frp)) can work too.  
These solutions only require host to install the tunneling app.  

### Playit.gg
<details><summary>Click to expand</summary>

[Video guide](https://www.youtube.com/watch?v=B_TeUYGh3PY). The difference is step 7 (tunnel type and port).  
1. Create an account on https://playit.gg/  
2. Download and install the app at https://playit.gg/download  
3. Open the app (playit.exe) and keep it running during hosting.  
4. Copy and paste the link in the app into your browser.  
5. Create a tunnel.  
6. Agree to not post malware on playit.gg.  
7. Set the tunnel type to TCP and the local port to `8469`.  
![playitgg](https://github.com/user-attachments/assets/455303d9-328a-4ee3-b5b7-6d97f47310bf)
8. Set the IP to `127.0.0.1` if it hasn't already.  
9. Check the app; it should be connected.  
![image](https://github.com/user-attachments/assets/c525358f-baa9-4fb5-8a47-c173bfab8aad)
10. Copy the selected address and give it to the players. For example, the address is _audio-merger.gl.at.ply.gg:49631_  
</details>  

### Ngrok support
<details><summary>Click to expand</summary>

Note: **The new Ngrok account requires credit card info now**. It's not recommended anymore for the new players.  
For free Ngrok account the address will be reset each time the Host disconnects, and it has limited bandwidth and usage(1GB/month).   

In Settings -> Multiplayer -> Network, there are Ngrok options:  

- `Enable Ngrok support`:  When enabled, the game will try to start up Ngrok. It will download Ngrok to the mod folder when hosting for the first time.  
- `Ngrok Authtoken`: By registering in Ngrok, you'll get an [authtoken from the dashboard](https://dashboard.ngrok.com/get-started/your-authtoken). Copy and paste it here.  
- `Ngrok Regions`: Available regions are us, eu, au, ap, sa, jp, in.
  
![ngrok-2](https://user-images.githubusercontent.com/50672801/168419788-8ed79a11-231f-4e9f-99b8-38014ba54307.jpg)

After installation, type `/info` in chat and copy the Ngrok address. The clients can join by inputting the Ngrok address.  
![info2](https://user-images.githubusercontent.com/50672801/167519193-8318f694-a51b-46fd-86c3-2a51849612ae.jpg)  
For example, client can now join by _0.tcp.jp.ngrok.io:16416_
</details>

## (C) VPN

There are many VPN services, such as [Radmin](https://www.radmin-vpn.com/), [Zerotier](https://www.zerotier.com/) or [Hamachi](https://www.vpn.net/).  
When using a VPN, port checkers can't determine if the connection is accessible. So port status in `/info` can be ignored.  
Instead, use the address provided by the VPN to connect.  
These solutions require both host and client to install the tunneling app.  

### Radmin
<details><summary>Click to expand</summary>  

1. Install and open the Radmin app  
2. Go to Network -> Create New Network. Set name and password.  
3. Let clients join the network. They can then connect using the IP shown in Radmin.

![After connection](https://user-images.githubusercontent.com/50672801/167518218-a77213db-a792-4164-b23e-8aaa0066a2f5.jpg)  
_For example, client can now join by 26.81.236.68_

</details>

### ZeroTier
<details><summary>Click to expand</summary>  

[How to Create a VPN tunnel with ZeroTier (Windows)](https://docs.digitalocean.com/products/paperspace/machines/how-to/create-vpn-tunnels/) is a tutorial on paperspace. For the latest version the difference is that in step 5 and 6 you'll need to open the control panel and enter Network ID there.  
  
Start ZeroTier app, click Open Control panel  
![zeroTier1](https://user-images.githubusercontent.com/50672801/167428217-55004de2-8b82-44cd-a689-8e1395ddf2b9.jpg)  

Enter Network ID in the input field below. After joining, the device will get a managed IP.  
![zerorTier3a](https://user-images.githubusercontent.com/50672801/167436907-646b48ce-c323-41ef-9274-390bb6167e57.jpg)  

If the network is private, the network owner will need to go to ZeroTier Central and click on the Auth button to approve each device.  
![zeroTier5a](https://user-images.githubusercontent.com/50672801/167436938-f7167dac-b08a-4dca-b09c-5e52f343a1c7.jpg)  
After joining the network, clients can now join the game by inputting the host's managed IP.  
</details>

***

# Reference

[Factorio wiki - Multiplayer](https://wiki.factorio.com/Multiplayer) - Joining a Multiplayer game section  
[Dyson Sphere Program Nebula multiplayer mod using Ngrok](https://www.youtube.com/watch?v=FpbDUSNgHww)  
[Enable online multiplayer in Single player world with playit.gg](https://www.youtube.com/watch?v=B_TeUYGh3PY) - 1 minute  
[戴森球计划FRP联机教程](https://www.bilibili.com/video/BV1gF41147Q6) - 14 minute video for FRP  
[連線到Minecraft基岩版伺服器：使用ZeroTier建立虛擬區域網路](https://youtu.be/r4k-sk-CXi0) - 3 minute video for ZeroTierOne v1.8.3  
