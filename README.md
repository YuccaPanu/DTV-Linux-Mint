# DTV – Lightweight Media & Streaming Launcher for Linux Mint

**DTV** is a lightweight, remote-controlled media and streaming launcher designed to give older mini-PCs and HTPCs (such as Intel Atom / NVIDIA ION systems) a second life as silent, fast, and easy-to-use living room or bedroom TV boxes.

*(Suomenkielinen kuvaus alempana / Finnish description below)*

---
<img width="1920" height="1080" alt="screenshot" src="https://github.com/user-attachments/assets/96447666-2c15-474e-81c7-c7973c5c3d75" />


## Features (English)

* **Full-Screen Kiosk Launcher:** Boots straight into a clean, dark-themed launcher with a clock, Google search bar, and one-click service icons.
* **Memory-Safe App Switching:** Automatically closes heavy browser/player processes when switching apps or returning home, keeping RAM usage low on 2–4 GB machines.
* **Included Services & Players:**
  * **Jellyfin:** Native *Jellyfin Media Player* with VDPAU hardware decoding.
  * **YouTube:** Ad-free *VacuumTube* TV interface with forced H.264 hardware acceleration (`h264ify`).
  * **Streaming Web Apps:** Isolated Chromium app profiles for *Netflix*, *Yle Areena*, *MTV Katsomo*, *Nelonen Ruutu*, and *Telkku*.
  * **DVD Playback:** *VLC Media Player* forced to 16:9 aspect ratio with `libdvdcss` support.
  * **Web Search & Power Off:** Launches full *Firefox* for web browsing, plus a dedicated remote-accessible **OFF** button.
* **Remote Control Support:** Pre-configured kernel keymaps (`hwdb`) and mouse toggle mode for **SnapStream Firefly / X10 / MCE** remotes.
* **Bilingual Manual:** Includes `DTV_Manual_FI_EN.pdf` (copied to the Desktop upon installation).

### Quick Installation (Linux Mint 21.x / Ubuntu 22.04)

Download `dtv_1.0_release.deb` from the **Releases** section and run:

```bash
sudo apt update
sudo apt install ./dtv_1.0_release.deb
sudo reboot
```

### Customization

* **Set your Jellyfin Server IP:** Edit `/opt/dtv/launcher.py` (default placeholder: `192.168.1.100:8096`).
* **Customize Icons / Wallpaper:** Edit `/opt/dtv/index.html` and replace `/opt/dtv/tausta.jpg`.
* **Remote Keybindings:** Edit `/etc/udev/hwdb.d/90-dtv-remote.hwdb` and run `sudo systemd-hwdb update && sudo udevadm trigger`.

---

## Ominaisuudet (Suomi)

**DTV** on kevyt, kaukosäädinohjattava viihde- ja suoratoistokeskus Linux Mintille. Se on suunniteltu erityisesti vanhojen mini-PC- ja HTPC-koneiden (kuten Intel Atom / NVIDIA ION) hyötykäyttöön television kaverina.

* **Selkeä Kiosk-käynnistin:** Käynnistyy suoraan koko ruudun valikkoon, jossa on kello, Google-haku ja suuret palvelukuvakkeet.
* **Muistia säästävä rakenne:** Sammuttaa taustalle jäävät selain- ja soitinprosessit aina sovellusta vaihdettaessa, jolloin kone toimii sulavasti myös pienellä keskusmuistilla.
* **Valmiit palvelut ja soittimet:**
  * **Jellyfin** (natiivi työpöytäsoitin rautapurulla)
  * **YouTube** (mainokseton *VacuumTube* TV-käyttöliittymällä ja H.264-tuella)
  * **Netflix, Yle Areena, MTV Katsomo, Nelonen Ruutu ja Telkku** (omat erilliset Chromium-profiilit kirjautumisten tallennukseen)
  * **DVD-levyn toisto** (*VLC Media Player* 16:9-kuvasuhteella)
  * **Google-haku** (avaa täysiverisen Firefox-selaimen) sekä kaukosäätimellä toimiva **OFF**-sammutuspainike.
* **Kaukosäädintuki:** Valmiit näppäinkartat ja hiirikytkin **SnapStream Firefly / MCE** -kaukosäätimille.
* **Kaksikielinen käyttöopas:** Asennus kopioi oppaan (`DTV_Manual_FI_EN.pdf`) suoraan työpöydälle.

### Asennus (Linux Mint 21.x)

Lataa `dtv_1.0_release.deb` **Releases**-osiosta ja asenna komennolla:

```bash
sudo apt update
sudo apt install ./dtv_1.0_release.deb
sudo reboot
```

### Muokkaaminen asennuksen jälkeen

* **Oman Jellyfin-palvelimen osoite:** Muokkaa tiedostoa `/opt/dtv/launcher.py` (oletuksena esimerkkiosoite `192.168.1.100:8096`).
* **Ulkoasu ja taustakuva:** Muokkaa tiedostoa `/opt/dtv/index.html` ja vaihda `/opt/dtv/tausta.jpg`.

---

*Created by **-J.Panu :)** under the MIT License.*

