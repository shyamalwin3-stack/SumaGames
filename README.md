# The Grand Museum

A browser-based 3D museum. Open `museum3d_v5.html` through a web server so the browser can load local image textures:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000/museum3d_v5.html`.

Keep the asset folders beside the HTML file when deploying:

- `rooms/` — gallery photographs used by the museum rooms.
- `admin_images/` — player and seated-character portraits.
- `memories/` — Memory Vault photographs. The optional voice note is expected at `memories/voice.mp3`.

The Memory Vault currently maps the six JPEG files present in `memories/`; add a seventh through Admin or add the photo to the configured manifest when ready.

The Admin panel's default password is `admin`. It only hides the controls in this browser and is not server-side authentication.
