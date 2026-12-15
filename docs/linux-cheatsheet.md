# Linux cheat sheet

## Moving around
| Command | What it does |
|---|---|
| `pwd` | Shows which folder I'm in |
| `cd ~` | Goes to my home folder |
| `ls -la` | Lists everything, including hidden files |

## Text tools
| Command | What it does |
|---|---|
| `grep ERROR app.log` | Shows only the lines with ERROR in them |
| `awk '{print $4}'` | Prints the 4th column |
| `sed 's/old/new/g'` | Replaces old with new |
| `cmd1 \| cmd2` | Sends cmd1's output into cmd2 |

## Permissions
| Command | What it does |
|---|---|
| `chmod +x file.sh` | Lets a script run |
| `sudo cmd` | Runs one command as admin |