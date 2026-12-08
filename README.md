# Only popping au server · Demos

GOTV demos from our CS:GO Legacy server, uploaded automatically every hour.

**Browse and download them on the website** (Settings → Pages shows the link), or straight from the **Releases** page.

To watch a demo: put the `.dem` file in your `csgo` folder and type `playdemo <filename>` in the console.

## How it works
`.github/workflows/sync-demos.yml` runs every hour. It downloads finished demos from the server's `csgo/logs/demos` folder over SFTP, uploads them to a Release for that day, then deletes them from the server.

It needs two repository secrets (Settings → Secrets and variables → Actions):
- `ZAP_SFTP_USER`: the SFTP username from ZAP's Files page
- `ZAP_SFTP_PASSWORD`: the SFTP password from ZAP's Files page
