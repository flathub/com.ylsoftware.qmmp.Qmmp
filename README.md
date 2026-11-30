# Qmmp

___Qt-based Multimedia Player___

Qmmp is a cross-platform audio-player, written with the help of the Qt library. 
It has two different user interfaces, Winamp/XMMS skins support and other features provided by plugins.

---

## Manual Install and Run

Make sure you follow the [setup guide for your Linux distribution](https://flathub.org/en/setup) before installing.

```bash
flatpak install flathub com.ylsoftware.qmmp.Qmmp
flatpak run com.ylsoftware.qmmp.Qmmp
```

## Building

```bash
git clone git@github.com:flathub/com.ylsoftware.qmmp.Qmmp.git
flatpak run org.flatpak.Builder build-dir --user --ccache --force-clean --install com.ylsoftware.qmmp.Qmmp.yaml
```

