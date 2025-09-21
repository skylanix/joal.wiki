Download with qBittorrent and Boost Your Ratio Using Joal, While Staying Behind a VPN

This guide presents a Docker configuration for downloading torrents while simulating credible activity on trackers, all while staying behind a VPN.

> ⚠️ This wiki is not designed to help or encourage you to download illegal content! You must comply with the legislation in your country. I cannot be held responsible for illegal activities resulting from your use.

[![](https://wiki.favrep.ch/uploads/images/gallery/2025-06/scaled-1680-/image-1749413813294.png)](https://wiki.favrep.ch/uploads/images/gallery/2025-06/image-1749413813294.png)
[![](https://wiki.favrep.ch/uploads/images/gallery/2025-06/scaled-1680-/image-1749413841198.png)](https://wiki.favrep.ch/uploads/images/gallery/2025-06/image-1749413841198.png)

### 1. Docker Compose for qBittorrent and Joal

Here's an example `docker-compose.yml` file configured for:

- **Gluetun**: a robust VPN container supporting many providers (Surfshark, NordVPN, Mullvad, etc.) to mask your IP address and protect your anonymity.
- **test_ip_vpn**: a lightweight tool to verify that the VPN is active and your public IP matches that of the VPN.
- **qBittorrent**: the powerful and easy-to-use torrent client, accessible via a web interface to manage your downloads.
- **Joal**: a torrent activity simulator allowing fake shares to be sent, to delay or avoid ratio restrictions on certain trackers.

**Important:**  
Adapt the volume paths according to the location of your data on your system.

The **Gluetun** container supports a large number of VPN providers, including:  
**AirVPN, Cyberghost, ExpressVPN, FastestVPN, Giganews, HideMyAss, IPVanish, IVPN, Mullvad, NordVPN, Perfect Privacy, Privado, Private Internet Access, PrivateVPN, ProtonVPN, PureVPN, SlickVPN, Surfshark, TorGuard, VPNSecure.me, VPNUnlimited, VyprVPN, WeVPN, Windscribe.**

For more information and to consult the complete documentation, go to:  
[https://github.com/qdm12/gluetun](https://github.com/qdm12/gluetun)

```yaml
services:
  gluetun:
    container_name: gluetun
    image: qmcgaw/gluetun
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    ports:
      - 6060:8080                         # Interface web Joal
      - 7070:7070                         # Interface web Qbittorent
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Zurich
      - VPN_SERVICE_PROVIDER=surfshark    # Other provider configs: https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=XXXXXX=     # Replace with your private key
      - WIREGUARD_ADDRESSES=10.14.0.2/16
      - SERVER_COUNTRIES=Switzerland
      - UPDATER_VPN=12h                   # Updates the VPN
      - DNS_ADDRESS=194.242.2.2           # Mullvad DNS
    networks:
      - gluetenbridge

  curl:
    image: curlimages/curl
    container_name: test_ip_vpn
    command: ["curl", "ipinfo.io"]
    restart: no
    network_mode: service:gluetun
    depends_on:
      gluetun:
        condition: service_healthy

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    restart: unless-stopped
    network_mode: service:gluetun
    depends_on:
      gluetun:
        condition: service_healthy
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Zurich
      - WEBUI_PORT=7070
      - TORRENTING_PORT=6881
    volumes:
      - /srv/qbittorrent/appdata:/config  # Make sure the folder matches your configuration
      - /mnt/nas_multimedia:/downloads  # Make sure the folder matches your configuration

  joal:
    image: ghcr.io/skylanix/joal:latest
    container_name: joal
    restart: unless-stopped
    network_mode: service:gluetun
    depends_on:
      gluetun:
        condition: service_healthy
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Zurich
    volumes:
      - /srv/joal/data:/data  # Make sure the folder matches your configuration
    command: 
      - "--joal-conf=/data"
      - "--spring.main.web-environment=true"
      - "--server.port=8080"
      - "--joal.ui.path.prefix=joal"
      - "--joal.ui.secret-token=YourToken"

networks:
  gluetenbridge:
    driver: bridge
```

#### VPN IP Verification

The `curl` service is there to verify the public IP used by the VPN. Display its logs after launch:
```bash
docker logs test_ip_vpn
```
You should see the IP address (that of the VPN). If it doesn't display, restart the container and verify again that you are properly connected to the VPN.

#### ⚠️ Important Warnings

- **Token Security:**  
  Replace `YourToken` with a strong unique password. Don't disclose it publicly and protect access to the Joal interface.

- **Joal Simulator Management:**  
  If your ratio is already satisfactory, to avoid risks of being banned by trackers, temporarily disable Joal by commenting out the `restart: unless-stopped` line in the `docker-compose.yml` file. This will prevent the container from restarting automatically (the simulator starts an upload as soon as it launches).

### 2. Access the qBittorrent Web Interface
The interface is accessible via:  
```
http://<server_ip>:7070
```

**The username is admin and the temporary password to change can be found in the container logs:**
```bash
docker logs qbittorrent
```

### 3. Access the Joal Web Interface

The interface is accessible via:  
```
http://<server_ip>:6060/joal/ui
```
Note: The path `/joal/ui` corresponds to the prefix defined in the configuration.

### 4. Initial Joal Configuration

1. Click on **"Edit Connection Settings"** in the interface.  
   ![Edit Settings](https://wiki.favrep.ch/uploads/images/gallery/2025-05/scaled-1680-/image-1747246990911.png)

2. Configure the parameters:  
   - **Server Address:** the IP or domain name of your server  
   - **Server Port:** `6060`  
   - **Path Prefix:** `joal`  
   - **Secret Token:** the token chosen in the docker-compose 
   - Click **Save**  
   ![Connection Settings](https://wiki.favrep.ch/uploads/images/gallery/2025-05/scaled-1680-/image-1747247035329.png)

### 5. Joal Configuration Settings

- Define the minimum and maximum simulated download speeds.
- Choose your preferred torrent client.
- Limit the number of torrents sent simultaneously.
- Specify the required ratio for each torrent (set `-1` for unlimited).
  
**Tip:** Don't push speeds too high to stay discreet.

### 6. Adding Torrents in Joal

Three possible methods:

- Drag and drop `.torrent` files into the Joal dashboard.
- Click the "+" button and select a file.
- Copy `.torrent` files directly to the `/srv/joal/data/torrents` folder.

### 7. Usage Tips

- Preferably select torrents with many seeds (sources) for the simulated sharing to be credible.
- Regularly monitor the status via the Joal interface.
- Consider tracker rules to avoid being banned.

If you need additional help or clarifications, feel free to ask!

**Note:** This tutorial is intended for moderate and responsible use of torrenting tools. Cheating can harm the tracker ecosystem and violate their terms of use.

### 8. Acknowledgments

I thank Linuxon, Mow, Chomiam and all the others for being the crash-testers, for reporting all my errors to improve this article!