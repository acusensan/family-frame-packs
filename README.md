# Frame Packs

Frame Packs is a mobile-first photography experience for sharing family trip photos as collectible packs. Family members choose a trip collection, swipe the **RIP** tab to open a pack, and reveal a randomized group of photos.

The project is designed to work as a lightweight static website. It can be stored on GitHub and deployed to an Android phone using Homedroid, then shared securely over the internet with a Cloudflare Tunnel.

## Features

- Mobile-first interface for Android and iPhone browsers
- Horizontal swipe gestures to change photo collections
- Smooth pack-ripping animation
- Haptic feedback on supported Android browsers
- Random photo selection when a pack is opened
- Full-screen photo viewer
- Swipe navigation inside the photo viewer
- Local collection progress saved in the browser
- No database required
- One `index.html` containing the HTML, CSS, JavaScript, pack list, and pack metadata
- Separate photo folders so images are easy to replace

## How the app works

Each photo collection is treated as a pack. A pack has:

- A cover image
- A collection name and accent color
- A list of photos
- A configured number of photos revealed per opening

When a visitor opens a pack, the browser randomly selects photos from that collection. Opened photos are saved with `localStorage`, so each device keeps its own collection progress.

Collection progress is not synchronized between devices. Clearing browser data, using private browsing, or pressing **Clear** resets the collection on that device.

## Project structure

```text
frame-packs/
├── index.html
├── README.md
└── packs/
    ├── neon-nights/
    │   ├── cover.jpg
    │   └── items/
    │       ├── 01.jpg
    │       ├── 02.jpg
    │       ├── 03.jpg
    │       └── 04.jpg
    ├── summer-drive/
    │   ├── cover.jpg
    │   └── items/
    └── chill-room/
        ├── cover.jpg
        └── items/
```

All application code and pack configuration are inside `index.html`. The `packs` directory contains only image files.

## Preparing family trip photos

Do not upload original full-resolution phone photos directly. Create web copies first.

Recommended settings:

- Format: WebP or optimized JPEG
- Long edge: 1,200 to 1,600 pixels
- Photo size: approximately 150 to 500 KB
- Pack cover size: approximately 100 to 300 KB
- Orientation: portrait photos work best, but landscape photos are supported

Remove GPS metadata before publishing. Google Photos downloads may preserve capture dates, device information, and location metadata.

Useful image tools include:

- Google Photos export or download
- Squoosh for browser-based resizing and WebP conversion
- ImageMagick for batch processing
- ExifTool for removing metadata

Example ImageMagick command:

```bash
magick input.jpg -auto-orient -resize "1600x1600>" -strip -quality 82 output.webp
```

## Adding a new photo pack

### 1. Create the photo folder

Add a folder inside `packs`:

```text
packs/cabo-2026/
├── cover.webp
└── items/
    ├── beach.webp
    ├── dinner.webp
    ├── boat.webp
    └── sunset.webp
```

Use lowercase folder and file names. Avoid spaces and accented characters in paths.

### 2. Add the pack to `PACK_FOLDERS`

Open `index.html`, search for `PACK_FOLDERS`, and add the folder name:

```javascript
window.PACK_FOLDERS = [
  'neon-nights',
  'summer-drive',
  'chill-room',
  'cabo-2026'
];
```

### 3. Add the pack configuration

Search for `window.PACK_DATA` and add a new entry:

```javascript
window.PACK_DATA['cabo-2026'] = {
  name: 'Cabo 2026',
  label: 'FAMILY TRIP',
  accent: '#D5B48C',
  cover: 'packs/cabo-2026/cover.webp',
  cardsPerPack: 4,
  items: [
    {
      id: 'cabo-beach',
      title: 'Beach Day',
      subtitle: 'Santa María Bay',
      rarity: 'COMMON',
      photo: 'packs/cabo-2026/items/beach.webp'
    },
    {
      id: 'cabo-dinner',
      title: 'Family Dinner',
      subtitle: 'San José del Cabo',
      rarity: 'RARE',
      photo: 'packs/cabo-2026/items/dinner.webp'
    },
    {
      id: 'cabo-sunset',
      title: 'Pacific Sunset',
      subtitle: 'Last evening',
      rarity: 'LEGENDARY',
      photo: 'packs/cabo-2026/items/sunset.webp'
    }
  ]
};
```

Every item must have a unique `id`. Supported rarity labels are `COMMON`, `RARE`, and `LEGENDARY`.

### 4. Test the paths

Image paths are case-sensitive on most web servers. For example, `Beach.webp` and `beach.webp` may be treated as different files.

## Removing a pack

1. Remove its name from `PACK_FOLDERS` in `index.html`.
2. Remove its `PACK_DATA` entry.
3. Delete its folder from `packs`.
4. Test the site again.

Visitors who opened that pack may still have old item IDs in browser storage, but the app ignores items whose pack no longer exists.

## Testing locally

Opening `index.html` directly may work, but a local web server gives more accurate results.

From the project directory, run:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

Test the site in Chrome's mobile device mode and on a real phone before deployment.

## GitHub setup

GitHub stores the project source and provides an easy way to update Homedroid deployments.

### 1. Create the repository

1. Sign in to GitHub.
2. Create a repository, for example `family-frame-packs`.
3. Use a private repository if it contains family photos and your GitHub plan and Homedroid deployment method support it.
4. Do not add a license that unintentionally grants reuse rights to private family photos.

### 2. Upload the project

Upload all files while preserving the folder structure:

```text
index.html
README.md
packs/
```

Using Git from a computer:

```bash
git init
git add .
git commit -m "Add family trip photo packs"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/family-frame-packs.git
git push -u origin main
```

### Privacy warning

A private GitHub repository protects the source repository, but the deployed website can still be public if Cloudflare Access is not configured. Do not commit original photos, OAuth secrets, Cloudflare tunnel tokens, API keys, or passwords.

## Deploying with Homedroid

The exact labels can differ by Homedroid version, but the deployment should follow this sequence.

### 1. Prepare the Android server

- Install Homedroid on the Android phone.
- Keep the phone connected to reliable power and Wi-Fi.
- Disable Android battery optimization for Homedroid.
- Allow unrestricted background activity.
- Enable automatic server startup after reboot if available.
- Use an 80% charge limit if the phone supports it.

### 2. Create the website deployment

In the Homedroid dashboard:

1. Open the website, hosting, or deployments section.
2. Choose deployment from GitHub if available.
3. Connect the `family-frame-packs` repository.
4. Select the `main` branch.
5. Set the project root to the repository root.
6. Configure it as a static website.
7. Use `index.html` as the entry file.
8. No build command is required.
9. Start or deploy the site.

If GitHub deployment is unavailable, download the repository ZIP, extract it, and point Homedroid's web hosting feature to the extracted folder.

### 3. Record the local service address

Homedroid should provide a local address and port, such as:

```text
http://127.0.0.1:8080
```

or:

```text
http://192.168.1.50:8080
```

Use the exact port shown by Homedroid. Test the LAN address from another device on the same Wi-Fi before configuring Cloudflare.

## Publishing with Cloudflare Tunnel

Cloudflare Tunnel creates an outbound connection from the Android phone to Cloudflare. You do not need to open a router port.

### Requirements

- A Cloudflare account
- A domain managed by Cloudflare
- A working local Homedroid website
- The Cloudflare Tunnel connector running through Homedroid or its Linux environment

### 1. Add the domain to Cloudflare

1. Add your domain in the Cloudflare dashboard.
2. Change the domain's nameservers at your domain registrar.
3. Wait until Cloudflare marks the domain as active.

A suitable public address is:

```text
https://trip.example.com
```

### 2. Create a tunnel

In the Cloudflare dashboard:

1. Open **Networking → Tunnels**.
2. Select **Create Tunnel**.
3. Name it `family-trip-phone`.
4. Copy the connector token or installation command.
5. In Homedroid, open its Cloudflare Tunnel, terminal, or app/module setup.
6. Install or start `cloudflared` using the token provided by Cloudflare.
7. Wait until the connector status shows **Healthy**.

Never commit the tunnel token to GitHub. Anyone with that token may be able to connect another connector to the tunnel.

### 3. Add the public hostname

Inside the Cloudflare tunnel, add a published application route:

| Setting | Example |
|---|---|
| Subdomain | `trip` |
| Domain | `example.com` |
| Service type | `HTTP` |
| Service URL | `http://127.0.0.1:8080` |

Replace port `8080` with the port assigned by Homedroid.

Cloudflare provides HTTPS to visitors while the tunnel connects to the local Homedroid service.

### 4. Protect the site with Cloudflare Access

Family photos should not be exposed through an unrestricted public hostname.

In Cloudflare Zero Trust:

1. Open **Access → Applications**.
2. Add a **Self-hosted** application.
3. Enter the complete hostname, such as `trip.example.com`.
4. Create an **Allow** policy.
5. Add specific family email addresses or an approved email domain.
6. Enable one-time PIN authentication.
7. Set an appropriate session duration, such as 7 days for trusted family devices.

A PIN implemented in `index.html` is not adequate protection because visitors could still request the photo files directly. Cloudflare Access protects the hostname before requests reach Homedroid.

## Updating the live site

When deploying from GitHub:

1. Replace or add optimized photos.
2. Update the pack configuration in `index.html`.
3. Commit and push the changes.
4. Run Homedroid's redeploy action or deploy hook.
5. Test the public site in a private browser window.

Example:

```bash
git add .
git commit -m "Add Cabo sunset photo pack"
git push
```

If Homedroid is configured to redeploy on every push, the update should happen automatically. Otherwise, trigger it from the Homedroid dashboard.

## Troubleshooting

### The website opens locally but not through Cloudflare

- Confirm that the tunnel is **Healthy**.
- Check that the public hostname points to the exact Homedroid local port.
- Try `http://127.0.0.1:PORT` and `http://localhost:PORT` as the tunnel service URL.
- Confirm that Homedroid and `cloudflared` are allowed to run in the background.
- Verify that the phone still has internet access.

### Photos are missing

- Check capitalization in the file path.
- Confirm the image was committed and pushed to GitHub.
- Confirm the `packs` folder was deployed with `index.html`.
- Avoid spaces and special characters in file names.
- Open the image URL directly to confirm it exists.

### Rip haptics do not work

The browser Vibration API works on many Android browsers. iOS Safari typically does not provide the same vibration behavior. The rip animation still works without haptics.

### Collection progress disappeared

Progress is stored in browser `localStorage`. It can disappear if the visitor clears site data, uses private browsing, changes browsers, or accesses the site through a different hostname.

### The Android server stops responding

- Disable battery optimization for Homedroid.
- Keep the phone connected to power.
- Turn off Wi-Fi sleep settings.
- Restart Homedroid and verify automatic startup.
- Check available storage and phone temperature.
- Avoid using an old or damaged battery unattended.

## Security checklist

Before sharing the link:

- [ ] The GitHub repository does not contain original high-resolution photos.
- [ ] GPS and sensitive metadata have been removed.
- [ ] No Cloudflare token or password is committed.
- [ ] Cloudflare Access is enabled.
- [ ] Only intended family email addresses are allowed.
- [ ] The Homedroid port is not forwarded directly through the router.
- [ ] The public site was tested in a private browser window.
- [ ] The Android phone has a screen lock and current security updates.

## Backup recommendations

Homedroid is the delivery server, not the only copy of the photos. Keep originals in Google Photos and maintain at least one additional backup. If the Android phone, SD card, or USB storage fails, redeploy the repository and optimized images to another device.

## License and family privacy

The application code can be licensed separately from the photographs. Family photos remain the property of their respective owners and should not be redistributed without permission.
