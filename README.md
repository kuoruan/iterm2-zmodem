# iterm2-zmodem

Zmodem for iTerm2

## Security hardening

- Pass file paths and dialog text to AppleScript as data to prevent script injection.
- Receive files with `rz --restricted --protect` to restrict received paths and protect existing files. Existing files are skipped rather than renamed or overwritten.
- Set `umask 077` for default file creation permissions. However, `rz` can restore permissions supplied by the sender, so received files are not guaranteed to remain private. Choose a private destination directory (for example, one with mode `700`) when receiving sensitive files.
- Keep dialog results and command lookup output out of the ZMODEM protocol stream.
- Preserve the sender's `-E` option to request renaming when a destination file already exists.

### Update an existing installation

From this checkout, back up and replace the script at the path configured in your iTerm2 triggers. For an installation in `~/.local/bin`:

```sh
cp -p "$HOME/.local/bin/iterm2-zmodem" "$HOME/.local/bin/iterm2-zmodem.backup-$(date +%Y%m%d-%H%M%S)"
install -m 755 iterm2-zmodem.sh "$HOME/.local/bin/iterm2-zmodem"
cmp iterm2-zmodem.sh "$HOME/.local/bin/iterm2-zmodem"
```

If your triggers use `/usr/local/bin/iterm2-zmodem`, replace that path instead. No trigger changes are needed when the installed path stays the same.

## Install

1. Install lrzsz.

```sh
brew install lrzsz
```

2. Save ```iterm2-zmodem.sh``` to your PATH

```sh
wget -qO /usr/local/bin/iterm2-zmodem https://github.com/kuoruan/iterm2-zmodem/raw/master/iterm2-zmodem.sh
chmod +x /usr/local/bin/iterm2-zmodem
```

3. Add triggers in iTerm 2 'Preferences...' -> 'Profiles' -> 'Advanced' -> 'Trigger', click 'Edit'

```
Regular expression: rz waiting to receive.\*\*B0100
Action: Run Silent Coprocess
Parameters: /usr/local/bin/iterm2-zmodem send
Instant: checked

Regular expression: \*\*B00000000000000
Action: Run Silent Coprocess
Parameters: /usr/local/bin/iterm2-zmodem recv
Instant: checked
```
