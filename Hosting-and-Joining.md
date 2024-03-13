# Hosting and Joining

[Make sure DSP is in the firewall whitelist](https://support.microsoft.com/en-us/windows/risks-of-allowing-apps-through-windows-defender-firewall-654559af-3f54-3dcf-349f-71ccd90bcc5c)!

## Joining

Players join by IP, or by Discord rich presence. 

### Join by IP

Go to Multiplayer -> Join Game, then enter the IP address of Host. If the port is not specified, it will use the default port of 8469.  

![join1](https://user-images.githubusercontent.com/50672801/167404644-d2e519f7-c1b8-42d0-a186-3c2485ffbf89.jpg)

### Join by Discord rich presence

This option require Host to have a public IP, or Ngrok address.  
You can accept an invitation from the Host, or send the Host a request to join the game. See [discord rich presence](https://discord.com/rich-presence) for more info.

**In order to send invites the host must go to Discord's User Settings -> Activity Status and make sure `Display current activity as a status message.` is turned on.**

![send invite to clients](https://user-images.githubusercontent.com/50672801/167411418-8b1ddf8b-2be6-4048-a0f4-a0843085cdb0.jpg)
![send join request to host](https://user-images.githubusercontent.com/50672801/167413949-c0544d56-d80e-478a-a0cc-9d486c4b29c0.jpg)

## Hosting

The default port is 8469, it is configurable in the settings. Nebula uses WebSocket to transfer packets, so the host needs to have a publicly accessible IP address for TCP:  

- Local IP - If both Host and client are in the same LAN.
- IPv6 IP  - If both Host and client have IPv6 addresses.
- IPv4 IP  - If Host is not behind NAT.  

Make sure to allow `DSPGame.exe` to pass through the firewall.  
Type `/info` in the in-game chat (open with `Alt + ~` by default) to see the port status.  
If the host is behind a NAT (port status closed), they have to NAT traversal.  
Below are some methods to do it. If you are new to networking, it's recommended to use [Ngrok](#ngrok-support).    


### (A) Port forwarding

[How to Port Forward – General Guide to Multiple Router Brands](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide/)  
If the router managing the NAT is accessible, you can do port-forwarding.  Once you forward the port, you can use `/info` (or online port check tool) to check the port status, it should show `Port status: Open`.  

<details><summary>Click to expand</summary>

#### UPnP/NAT-PMP support

- `Enable UPnp/Pmp support` - When enable, it will try use [Open.NAT](https://github.com/lontivero/Open.NAT) to forward the port if your NAT devices support UPNP (Universal Plug & Play) and/or PMP (Port Mapping Protocol).  
  
![upnp-pmp](https://user-images.githubusercontent.com/50672801/168454976-cf7192fc-639f-4af4-aa7a-bb14240505d4.jpg)
</details>

### (B) Reverse proxy

Nebula has built-in [Ngrok](https://ngrok.com/) support ([Video guide](https://www.youtube.com/watch?v=FpbDUSNgHww)). Other options like FRP ([Fast Reverse Proxy](https://github.com/fatedier/frp)) can work too.  
  
<details><summary>Click to expand</summary>

#### Ngrok support

In Settings -> Multiplayer -> Network, there are Ngrok options:  

- `Enable Ngrok support`:  When enabled, the game will try to start up Ngrok. It will download Ngrok to the mod folder when hosting for the first time.  
- `Ngrok Authtoken`: By registering in Ngrok, you'll get an [authtoken from the dashboard](https://dashboard.ngrok.com/get-started/your-authtoken). Copy and paste it here.  
- `Ngrok Regions`: Available regions are us, eu, au, ap, sa, jp, in.
  
![ngrok-2](https://user-images.githubusercontent.com/50672801/168419788-8ed79a11-231f-4e9f-99b8-38014ba54307.jpg)

After the installation is completed, type `/info` in chat and then copy the Ngrok address. The clients can now join by inputting the Ngrok address.  
![info2](https://user-images.githubusercontent.com/50672801/167519193-8318f694-a51b-46fd-86c3-2a51849612ae.jpg)

Note: For free Ngrok account the address will be reset each time the Host disconnects, and it has limited bandwidth and usage.  
</details>

### (C) VPN

There are many VPN services, such as [Radmin](https://www.radmin-vpn.com/), [Zerotier](https://www.zerotier.com/) or [Hamachi](https://www.vpn.net/).  
If you're using a VPN, port checkers won't be able to determine if the connection is accessible. Use the provided address to connect.  

<details><summary>Click to expand</summary>  

#### Radmin

Open the Radmin app and go Network -> Create New Network, and set your name and password.  
Let Clients join the network, then the Clients can connect to the IP shown in Radmin.  
![After connection](https://user-images.githubusercontent.com/50672801/167518218-a77213db-a792-4164-b23e-8aaa0066a2f5.jpg)

#### ZeroTier

[How to Create a VPN tunnel with ZeroTier (Windows)](https://support.paperspace.com/hc/en-us/articles/115004997928-How-to-Create-a-VPN-tunnel-with-ZeroTier-Windows-) is a tutorial on paperspace. For the latest version the difference is that in step 5 and 6 you'll need to open the control panel and enter Network ID there.  
  
Start ZeroTier app, click Open Control panel  
![zeroTier1](https://user-images.githubusercontent.com/50672801/167428217-55004de2-8b82-44cd-a689-8e1395ddf2b9.jpg)  

Enter Network ID in the input field below. After joining, the device will get a managed IP.  
![zerorTier3a](https://user-images.githubusercontent.com/50672801/167436907-646b48ce-c323-41ef-9274-390bb6167e57.jpg)  

If the network is private, the network owner will need to go to ZeroTier Central and click on the Auth button to approve each device.  
![zeroTier5a](https://user-images.githubusercontent.com/50672801/167436938-f7167dac-b08a-4dca-b09c-5e52f343a1c7.jpg)  
After joining the network, clients can now join the game by inputting the host's managed IP.  
</details>

## Reference

[Factorio wiki - Multiplayer](https://wiki.factorio.com/Multiplayer) - Joining a Multiplayer game section  
[Dyson Sphere Program Nebula multiplayer mod using Ngrok](https://www.youtube.com/watch?v=FpbDUSNgHww)  
[戴森球计划FRP联机教程](https://www.bilibili.com/video/BV1gF41147Q6) - 14 minute video for FRP  
[連線到Minecraft基岩版伺服器：使用ZeroTier建立虛擬區域網路](https://youtu.be/r4k-sk-CXi0) - 3 minute video for ZeroTierOne v1.8.3  
