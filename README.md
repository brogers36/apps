# Apps de mapudungun

Todas las apps para aprender mapudungun en un solo lugar, para instalarlas sin App Store ni Google Play:
https://brogers36.github.io/apps/

Kewün Newen, Mapudungukeaiñ Fill Püle, Tañi Nemülkawe, el constructor de verbos y Ruka mew. Cada tarjeta abre la app y muestra cómo instalarla en iPhone, Android o computador. La página misma también se instala como app (PWA).

Gratis, sin anuncios y sin compras. © 2026 Brandon M. A. Rogers.

This hub lives in its own repository on purpose: an address inside another app's folder (for example /Mapudungukeain/) can be claimed by that app once installed, and the browser then opens the app instead of offering to install the hub.

## Novedades

The hub shows what is new in all five apps: `novedades.js` reads each app's `novedades.json` (same address, so what a player has seen in an app counts here too), and with "🔔 Avisarme" the hub's service worker (`novedades_sw.js`) checks them about twice a day where the browser allows it and shows a notification. The entries are written in each app's repository (`tools/novedad.py`). Keep `novedades.js` and `novedades_sw.js` identical to the copies in Mapudungukeain.
