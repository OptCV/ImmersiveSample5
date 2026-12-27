Amber
=====
Two independent Gaussian splats: a turning amber flacon in a teal gallery.

Package splat-showcase-web-20261227-162306-4cc7df
Prepared for: website or iframe

CONTENTS
  index.html    Start page
  assets/       Compiled browser code and media
  licenses/     Notices of the included open source software
Keep the folder structure. The package needs no installation, account or internet service.

WEBSITE
Upload all files to any static HTTPS host. Every path is relative, so a subfolder works.
To embed the piece, change the address and paste this into your page:

    <iframe src="/campaigns/example/" title="Amber"
      style="width:100%; aspect-ratio:16/9; border:0"
      allow="fullscreen; accelerometer; gyroscope"></iframe>

The piece fills its frame. For phones a tall frame such as aspect-ratio:9/16 also works.
If your site sends a Content-Security-Policy, this one is sufficient:

    default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' blob: data:;
    script-src 'self' 'wasm-unsafe-eval'; worker-src blob:; connect-src 'self' blob: data:

DEDICATED DISPLAY
Browsers block parts of the piece when index.html is opened by double click. Serve the
folder locally instead. No internet connection is needed.

1. Open PowerShell in the extracted folder.
2. Paste the following and press Enter. It uses only parts of Windows.

    $root = (Get-Location).Path
    $types = @{ '.html'='text/html; charset=utf-8'; '.js'='text/javascript'; '.css'='text/css'; '.txt'='text/plain; charset=utf-8'; '.png'='image/png'; '.webp'='image/webp'; '.jpg'='image/jpeg'; '.webm'='video/webm'; '.mp4'='video/mp4'; '.glb'='model/gltf-binary' }
    $server = [Net.HttpListener]::new()
    $server.Prefixes.Add('http://localhost:8090/')
    $server.Start()
    while ($server.IsListening) {
      $c = $server.GetContext()
      try {
        $name = [Uri]::UnescapeDataString($c.Request.Url.AbsolutePath).TrimStart('/')
        if ($name -eq '') { $name = 'index.html' }
        $file = [IO.Path]::GetFullPath([IO.Path]::Combine($root, $name))
        if ($file.StartsWith($root + '\') -and [IO.File]::Exists($file)) {
          $type = $types[[IO.Path]::GetExtension($file)]
          $c.Response.ContentType = $(if ($type) { $type } else { 'application/octet-stream' })
          $bytes = [IO.File]::ReadAllBytes($file)
          $c.Response.ContentLength64 = $bytes.Length
          $c.Response.OutputStream.Write($bytes, 0, $bytes.Length)
        } else { $c.Response.StatusCode = 404 }
      } catch { } finally { $c.Response.Close() }
    }

3. Open http://localhost:8090/ and press F11, or start Edge in kiosk mode from a second
   PowerShell window. Alt+F4 closes it.

    Start-Process msedge "--kiosk http://localhost:8090/ --edge-kiosk-type=fullscreen"

Close the first PowerShell window to stop the server. With Python 3 installed this is a shorter alternative:

    py -3 -m http.server 8090 --bind 127.0.0.1

For permanent operation ask your technician to set up a local web server that starts with
the computer.

USING IT
  Mouse      Move over the picture
  Touch      Drag sideways. Vertical swipes still scroll the page
  Keyboard   Tab to the picture, arrow keys to look around, Home to reset
  Tilt       Phones and tablets show a tilt button. Nothing is requested before you press it.
             If permission is denied, dragging keeps working. Tilt needs HTTPS.
  Pause and fullscreen are at the top right. With the system setting for reduced motion the
  piece stays still. Text and links always remain available.

BROWSERS
Current versions of Edge, Chrome, Firefox and Safari with WebGL 2. Automated checks ran in
Chromium. Please check your own devices before publishing.
If 3D graphics are unavailable, a still picture with the same text and actions appears.

TROUBLESHOOTING
  Blank page     It was opened from disk. Use a web address or the local server above.
  Missing media  Upload the complete assets folder.
                 The host must deliver .ply files. Allow this file type if they return an error.
  No motion      Check the pause button and the reduced motion setting of the system.
