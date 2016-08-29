## Checking audio out (jack) works ok

install alsa(audio): **"apt-get alsa-base"**

run **"alsamixer"** 

(needs hdmi connection to watch it most possibly, ssh seems displays not so good, but possible to do needed actions)

select **"lineout"** , select "**M**" (shows Off by default, after M -> must show On)

test sound: **"aplay your.mp3"**

NB:
useful command to control volume level **"amixer set 'Lineout volume control' 90%"** 

## MPD (main radio/player)



install MPD: _**"apt-get mpd"**_
making folders:
mkdir /root/mpd
mkdir /root/music
mkdir /root/mpd/playlists 

editing configuration:
nano /etc/mpd.conf
paste this:
# Сonfiguration file for MPD.
music_directory         "/root/music"
playlist_directory      "/root/mpd/playlists"
db_file                 "/root/mpd/database"
bind_to_address         "any"
input {
        plugin "curl"
}
audio_buffer_size               "8192"

save it: Ctrl+X - yes

nano /root/mpd/playlists/kpop.m3u




# MPC (mpd control client)

install: _**"apt-get mpc"**_

list of commands: [http://linux.die.net/man/1/mpc](http://linux.die.net/man/1/mpc)

usefull commands:
- _mpc lsplaylists_
- _mpc load radio_ //radio.m3u
- _mpc play 1_ //2,3,4...

