# Offline-Playlist

## Debian Installation:

```
sudo apt install ffmpeg mp3gain python3.13-venv -y
curl -fsSL https://deno.land/install.sh | sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
exit
```

## Arch Installation:

```
sudo pacman -Syu --needed --noconfirm deno ffmpeg git python unzip
yay -Syu mp3gain
git clone https://github.com/LeonardAbbas/Offline-Playlist.git
cd Offline-Playlist/
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## To Run

Always update before running

```
git pull
source .venv/bin/activate
pip install --upgrade -r requirements.txt
python update.py
```

## Check for unlisted videos
Note: takes 12 hours to run
```
yt-dlp --skip-download --sleep-requests 2 --print '%(playlist_index)s   %(availability)s   %(id)s   %(title)s' 'https://www.youtube.com/playlist?list=PLLrZ_MgFFAB_yF8QNecKLEmBiVfXM4L2H' > videos.txt
```

## Playlist Rules:

1. Songs should not be too long or too short (between 30s to 7min roughly)
2. No duplicate songs
3. No age restricted videos
4. Song should be the best version of that song
5. If the song is on YouTube Music it should be added from there because the metadata and audio quality will be better
6. Avoid adding Nintendo music because they keep taking them down
7. Based songs only
8. No AI generated music
