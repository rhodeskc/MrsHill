## Rejoining tux session

```bash
mysession=$(tmux ls | grep -v "(attached)" | awk -F: '{ print $1 }')
tmux attach -t ${mysession}
# tmux kill-session -t $mysession
```

## Enlisting into a new git branch

```bash
git clone git@github.com:USERNAME/REPO.git
```

```bash
git remote set-url origin git@github.com:USERNAME/REPO.git
git push
```

For a sparse checkout 

```bash
git clone --depth 1 --filter=blob:none --sparse git@github.com:rhodeskc/123456.git
git sparse-checkout set DogPictures
```

## Resetting 

If you know the commit hash, reset to that point and force push. This will reset HEAD to that commit.
```
git reset --hard cab7301
git push --force
```

## Formatting USB drives

```bash
# lsblk to get the /sda /sdb stuff
lsblk -o name,label,fstype,uuid,type 
sudo mkfs.exfat -n "gordon" /dev/sda1
sudo mkfs.exfat -n "ramsey" /dev/sdb1
```

## AWK printing only specific lines

```bash
LINKNAME="wlp2s0"
ifconfig | grep wlp2s0 --after-context 3
    iw dev $LINKNAME link | \
    awk -F':[[:space:]]*' '
    /^[[:space:]]*SSID:/        {ssid=$2}
    /^[[:space:]]*freq:/        {freq=$2}
    /^[[:space:]]*signal:/      {signal=$2}
    /^[[:space:]]*rx bitrate:/  {rx=$2}
    /^[[:space:]]*tx bitrate:/  {tx=$2}
    END {
        if (ssid=="") { print "disconnected"; exit }
        print "SSID:", ssid
        print "Frequency (MHz):", freq
        print "Signal (dBm):", signal
        print "RX bitrate:", rx
        print "TX bitrate:", tx
    }'
```

Analysing fan output to look at high fan usage

```bash
    sar -m FAN | awk 'BEGIN{myhdr="rpm"; zeroes="0.00"} (NR < 10 && $4 == myhdr) || ($3 == 1 && $4 != zeroes)'
```

Using this approach to:

- sort files in order of created time (oldest first) for the last 7 days
- Remove all zeroes from the fan output
- Locate any contiguous blocks of usage where fan usage was high for more than 25 minutes
- Output the times and durations for this.

```bash
find /var/log/sa -maxdepth 1 -iname 'sa[0-9]*' -type f -printf '%T@ %p\0'   | sort -zn | cut -zd' ' -f2-   | xargs -0 -I{} sh -c 'sar -m FAN -f "{}" 2>/dev/null'   | awk '
BEGIN {
    zeroes = "0.00"
    thresh = 900   # 15 min, in seconds
    sessionminlim = 25 # Minimum high fan time.
}
/^Linux/ {
    split($4, d, "/")
    curmon = d[1]; curday = d[2]; curyear = d[3]
    next
}
$3 == 1 && $4 != zeroes {
    split($1, t, ":")
    hh = t[1]; mm = t[2]; ss = t[3]
    if ($2 == "PM" && hh != 12) hh += 12
    if ($2 == "AM" && hh == 12) hh = 0
    epoch = mktime(curyear" "curmon" "curday" "hh" "mm" "ss)

    if (start == "") {
        start = curmon"/"curday" "$1" "$2
        startsec = epoch
    } else if (epoch - prevsec > thresh) {
            durmin = int((prevsec - startsec) / 60) + 10
        if(durmin > sessionminlim) {
            printf "%s   Duration: %d min\n", start, durmin
        }
        start = curmon"/"curday" "$1" "$2
        startsec = epoch
    }
    prevsec = epoch
}
END {
    if (start != "") {
        durmin = int((prevsec - startsec) / 60) + 10
        
        if(durmin > sessionminlim) {
            printf "%s   Duration: %d min\n", start, durmin
        }
    }
}'
```

## Enable or disable automatic login

```bash
AUTOLOGIN_FILE=$(grep -rl 'Autologin\|autologin' /etc/sddm.conf /etc/sddm.conf.d/ 2>/dev/null)
echo $AUTOLOGIN_FILE
# /etc/sddm.conf.d/kde_settings.conf
# DISABLE:   $ sed "1,4s/^/# /" $AUTOLOGIN_FILE
# AUTOLOGIN: $ sed "1,4s/# //" $AUTOLOGIN_FILE
sudo vi $AUTOLOGIN_FILE
```

Output of what it normally looks like
```bash
# $ sed -n 1,6p $AUTOLOGIN_FILE
# [Autologin]
# Relogin=false
# Session=plasmax11
# User=cornelius
```

## Creating autostarting scripts for tmux

On next startup, this will create a file under `$/.config/autostart` called `tmux-starter.sh.desktop` with the startup information, and move the script itself to `~/.config/old-autostart-scripts`.

```bash
mkdir -p ~/.config/autostart-scripts/
cat << 'EOF' > ~/.config/autostart-scripts/tmux-starter.sh
#!/bin/bash

# Assumes MySpecialBlueProfile profile exists.
konsole --profile MySpecialBlueProfile -e tmux new -A -s "DEFAULT_SESH_${RANDOM}" -d -c "$HOME" \; split-window -h -c "$HOME/git" \; split-window -c "$HOME/scripts" \; split-window -c "$HOME/Dropbox" \; select-layout tiled \; attach-session
EOF

chmod +x ~/.config/autostart-scripts/tmux-starter.sh
```

```bash
# Also used this for the 2x vertical with agy running in the left window
konsole -e tmux new -A -s "DEFAULT_SESH_8675309" -d -c "$HOME/git_p" "agy" \; split-window -h -c "$HOME/git_p" \; attach-session
```

## SSH configuration updates
Experimental: Not confirmed
May need to add IdentityFile references under Host * instead, but this should work.
```
Host github.com
    ForwardX11 no
    IdentityFile /home/cornelius/.ssh/id_ed25519_github
    IdentitiesOnly yes

Host *
  IgnoreUnknown UseKeychain
  AddKeysToAgent yes
  UseKeychain yes
```

## Diff two dates in bash
```
DATE1=$(date -d "2026-06-28T08:08:06+08:00")
DATE2=$(date)

SEC_START=$(date -d "$DATE1" +%s)
SEC_END=$(date -d "$DATE2" +%s)
DIFF_SEC=$(( SEC_END - SEC_START ))

SEC=$(( DIFF_SEC % 60 ))
MIN=$(( (DIFF_SEC / 60) % 60 ))
HRS=$(( (DIFF_SEC / 3600) % 24 ))
DAYS=$(( DIFF_SEC / 86400 ))

echo "Time elapsed: ${DAYS}d ${HRS}h ${MIN}m ${SEC}s"
```

## SAR on fan information for nonzero fan

```sh
find /var/log/sa -maxdepth 1 -iname 'sa[0-9]*' -type f -printf '%T@ %p\0' \
| sort -zn | cut -zd' ' -f2- \ 
| xargs -0 -I{} sh -c 'sar -m FAN -f "{}" 2>/dev/null'
```

## Find and rename files using search and replace 

Finding all files with "Let's" and renaming it with "Lets"

```sh
find . -iname "*Let's*" -print0 | while IFS= read -r -d '' f; do \
    new="${f//Let\'s/Lets}";
    mv -v -- "$f" "$new";
done
```

```sh
for f in *Let\'s*; do
    mv -v -- "$f" "${f//Let\'s/Lets}"
done
```

## Measure a command

There's always "time" but also:

```sh
start=$SECONDS
# ...
end=$SECONDS
diff=echo "$end-$start" | bc
# Nice format
date -u -d @"$diff" +'%-Mm %-Ss'
# or
printf '%(%H:%M:%S)T\n' $diff
```

This approach can be used to echo to files how long something took and what command was used.

## Finding the source of errors in Journal logs

Was used to identify a large number of errors in Helldivers 2, where the GPU code was flooding the journal with flip errors. Counts errors by source and displays the top 10, biggest first.

```sh
journalctl --since "1 hour ago" --no-pager -o short |
    awk -v h="${HOSTNAME}" '$4==h {print $5}' |
    sed 's/\[.*//; s/:$//' | 
    sort | uniq -c | sort -rn | 
    head
```


