The ARCA Network Route

An animated, game-style map of the ARCA Network overland route. Press Play and a vehicle drives through all 49 stops of the ARCA Camp Directory, from the United States in the north to Brazil in the south-east, with a ferry leg across the Darién Gap.

Play it: https://YOUR-USERNAME.github.io/arca-network-route/

(Replace YOUR-USERNAME and the repository name with your own once GitHub Pages is enabled.)

Features
49 stops in one continuous route, with the name, city and country shown at every stop
Three vehicles to choose from: Camper van (Sprinter-style), Adventure bike (BMW GS-style motorcycle) and Touring bicycle
Live counters for stops reached and kilometres travelled
Speed control (1×, 2×, 4×), restart, and a camera that either follows the vehicle or shows the full map
Fullscreen button
A ferry leg between Panama and Colombia, because there is no road through the Darién Gap
Responsive: works on desktop and mobile
A single HTML file with no external libraries, no tracking and no API keys, so it works offline
Controls
Control	What it does
Play / Pause / Resume	Starts, pauses and resumes the trip
Restart	Goes back to the first stop
Speed 1× / 2× / 4×	Changes the travel speed
Camera: follow / full map	Switches between following the vehicle and the whole route
Fullscreen	Fills the screen (see the note below about embeds)
Space bar	Play or pause while the game is focused
Run it locally

Download index.html and open it in any modern browser. Nothing needs to be installed.

Publish it with GitHub Pages
Put the file in the repository root and name it index.html.
Go to Settings → Pages.
Under Source, choose Deploy from a branch, select the main branch and the / (root) folder, then save.
After a minute or two, the site is available at https://YOUR-USERNAME.github.io/REPOSITORY-NAME/.
Use it on Google Sites
Link (recommended): add a button to your page that links to the GitHub Pages address and opens in a new tab. The game then fills the whole screen.
Embed: in Google Sites, go to Insert → Embed → By URL and paste the GitHub Pages address. Google Sites may block the Fullscreen button inside an embed, so keep the link button as well.
Customize

Everything lives in index.html.

Stops: edit the S array in the script. Each stop has id, name, country, city, lat, lon, x and y. The x and y values are the stop's position on the drawn map in a 1000-unit-wide Mercator projection:
x = (lon + 128) × 1000 / 95
y = (m(48) − m(lat)) × 1000 / 95, where m(φ) = ln(tan(π/4 + φ/2)) expressed in degrees (multiply by 180/π)
Colours: the map and interface colours are defined in the <style> block (classes starting with arca-).
Vehicles: each vehicle is a small SVG group (arca-mh, arca-mo, arca-bk). Wheels are marked with the class arca-w so they spin while the vehicle moves.
Trip length: at 1× the drive takes about 70 seconds plus a short pause at each stop. Change TOTAL/70 in the script to make it faster or slower.
Notes
The route joins the stops with straight lines. It is a visual guide, not a road route, and the kilometres shown are straight-line distances, so real road distances are longer.
The order of the stops was arranged to avoid long backtracking, and is not part of the original directory.
Country outlines come from Natural Earth (public domain), simplified for this map.
Español (resumen)

Juego animado con la ruta de ARCA Network: al pulsar Play, un vehículo (camper, moto de aventura o bicicleta de viaje) recorre las 49 paradas del directorio. Es un solo archivo HTML, sin claves ni librerías. Para publicarlo, súbelo como index.html a un repositorio y activa GitHub Pages en Settings → Pages.

License
