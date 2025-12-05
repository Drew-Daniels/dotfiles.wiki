# Configuration

Generate initial configuration file in `~/.config/streamrip/config.toml`

```bash
rip url <some-tidal-album-or-song-url>
```

Authenticate w/ Tidal.

Update the following settings in the automatically created config file

```bash
nvim ~/.config/streamrip/config.toml

# OR, on Mac
nvim ~/Library/Application Support/streamrip/config.toml

```

```yml
[downloads]
folder = "/home/drew/Music"

# ... 

[tidal]
quality = 2
download_videos = false

# ...

[filepaths]
add_singles_to_folder = true

# ... 

[lastfm]
# The source on which to search for the tracks.
source = "tidal"
```

# Long term storage

Copy files to SSD, and do not worry about preserving original permissions/file owner information (since this won't carry over to the external SSD):

```bash
sudo rsync -av --progress --no-o --no-g --remove-source-files ~/Music/* /run/media/drew/FilesSSD/Music/
```
