Better Serato USB export. Beats Serato's sync by putting all files in 1 folder (without duplicates) and only copying changed files, unlike Serato's sync which takes forever and creates many duplicate file locations

_Currently designed for Python 3.12+. If you would like backwards compatibility with an older version, please reach out!_

# Installation

```cmd
pip install serato-usb-export
```

# Usage

**NOTE: replaces existing crates on flash drive! (but does not delete existing track files)**
_(TODO: ability to merge with existing)_

_Quote crate matchers (e.g. `"*"`) so your shell doesn't expand them into file names._

**Windows**

```cmd
serato_usb_export --drive E --crates "*"
```

**Mac**

```cmd
serato_usb_export --drive "/Volumes/MY_USB/" --crates "*"
```

**Linux**

```cmd
serato_usb_export --drive "/media/dave/MY_USB/" --crates "*"
```

### More examples
_**See [Arguments](#Arguments) section below for configuration info**_

```cmd
serato_usb_export --drive E --crates "*house*" "*techno*" "*bass*" --root_crate="Dave USB Drive"
```


**Arguments**

- `serato_usb_export --help`

  See argument usage
- `-d, --drive`

  Directory of the destination drive. Example: `E` on Windows, `/Volumes/USB` on macOS

- `-c, --crates`

  Glob or Regex matcher for the names of crates and smartcrates to sync, without the file extension, e.g. `*house*`. Can pass multiple, e.g. `*house* *techno*`. To copy all crates, pass `*`

- `-s, --source`

  The library to export from: its `_Serato_` folder, or the drive it's on (e.g. `D` on Windows, `/Volumes/Music` on macOS). Defaults to the home library, `~/Music/_Serato_`

- `-r, --root_crate`

  Not required, but is nice when plugging your drive into another DJ's laptop. Sets all crates to be within this crate on the destination drive

- `--delete_unused_tracks`

  Delete every other file in the drive's Tracks folder, such as tracks since taken out of the crates

Options take hyphens or underscores between words, either way, such as `--root-crate` or `--root_crate`.

### Contributing / Issues

_This is a wrapper of my [serato-tools](https://github.com/bvandrc/serato-tools) package. Please open issues and contribute there._
