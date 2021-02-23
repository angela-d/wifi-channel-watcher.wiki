Channel suggestions (what channels are considered or ignored) are currently hardcoded in the script.  If you're in an area that has a wider options of channels legally available, you can easily modify the script to remove those channels from the `IGNORE` filter.

I opted to exclude DFS/Radar channels from the assessments and suggestions, because if radar is in use nearby - it will cause poor performance or disconnects and I personally, do not have these channel numbers memorized and found myself often putting my router on them, only to have garbage wifi shortly after.

[Netbeez](https://netbeez.net/blog/dfs-channels-wifi/) has a concise writeup about why DFS/Radar channels aren't ideal for use.

***
## 2GHz Users
You may find this application to be rather noisy if you opt to have short-interval notifications.

If you opt for a systemd install, consider modifying the [default interval from 10m](https://github.com/angela-d/wifi-channel-watcher/wiki/Customizing#for-systemd-installations) notifications to something greater, or, use 5GHz if you have a dual-radio router - or no particular need for 2GHz.