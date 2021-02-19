## Option 1: Most cross-platform support
*(won't run properly via cron without importing user display env, or having an active session)*
```bash
git clone https://github.com/angela-d/wifi-channel-watcher.git
```
Done.

### Running Wifi Channel Watcher
```bash
cd wifi-channel-watcher && ./channel-watcher
```
(substitute `./` if running via cron: `/your/local/path/to/wifi-channel-watcher/channel-watch`)

***
## Option 2: systemd required for this approach
1. After cloning (see steps above), run `channel-watch` with the **installservice** argument:
2. ```bash
    ./channel-watch installservice
   ```
  - This will create a **systemd *user* service** (root not required)
  - Additionally, a timer service will be created (systemd style cron)

That's it!