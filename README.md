# Boxd Bridge

Move your "watch later" lists from streaming services to your [Letterboxd](https://letterboxd.com) watchlist in one go, instead of adding films one by one.

**Use it here:** https://pabloogooitia.github.io/boxd-bridge/

## Supported services

| Service | List page |
|---|---|
| Filmin | `filmin.es/tu-filmin/para-ver-despues` |
| Netflix | `netflix.com/browse/my-list` ("My List" row) |
| HBO Max | My Stuff › My List |
| Prime Video | My Stuff › Watchlist |
| Disney+ | Watchlist |

## How it works

1. **Install the grabber.** Drag the "Grab list" button from the page to your bookmarks bar.
2. **Grab each service.** Open your list in a desktop browser and click the bookmark. It scrolls the page (or steps through the carousel) until every title has loaded, then shows what it found.
3. **Paste into Boxd Bridge.** Copy the result and paste it into the tool. Repeat for each service; titles that appear on several services are merged.
4. **Review and export.** Fix titles, add years if you like, untick anything you don't want (TV series are unticked by default) and download the CSV.
5. **Import into Letterboxd.** From your watchlist, use the import option and upload the CSV. Letterboxd shows how it matched each title before you confirm.

## Privacy

Everything runs in your browser. The bookmarklet only reads the page you have open, and the tool keeps your list in the browser's local storage. There is no server and nothing is sent anywhere.

## When a service breaks

Streaming sites change their markup often. If the grabber finds no titles or picks up the wrong ones, click **"Copy diagnostics"** in its panel. It copies a snippet of the page structure that can be used to fix the grabber.

## Languages

The interface is available in English and Spanish (EN / ES toggle at the top right). The grabber uses the language that was selected when you dragged it to your bookmarks bar.

---

## Español

Pasa tus listas de "ver más tarde" de Netflix, Prime Video, HBO Max, Disney+ y Filmin a tu watchlist de Letterboxd de una vez, sin añadir las películas una a una.

**Úsala aquí:** https://pabloogooitia.github.io/boxd-bridge/ (pulsa **ES** arriba a la derecha para verla en castellano).

1. **Instala el capturador.** Arrastra el botón "Capturar lista" a la barra de marcadores.
2. **Captura cada servicio.** Abre tu lista en el ordenador y pulsa el marcador. Recorre la página o el carrusel hasta cargar todos los títulos.
3. **Pega en Boxd Bridge.** Copia el resultado y pégalo en la herramienta. Repite con cada servicio; los duplicados se juntan.
4. **Revisa y exporta.** Corrige títulos, añade años si quieres, desmarca lo que no toque (las series vienen desmarcadas) y descarga el CSV.
5. **Importa en Letterboxd.** Desde tu watchlist, usa la opción de importar y sube el CSV. Letterboxd te enseña cómo ha emparejado cada título antes de confirmar.

Todo funciona en tu navegador: no hay servidor y no se envía nada a ningún sitio. Si un servicio cambia su web y el capturador falla, pulsa **"Copiar diagnóstico"** en su panel para ver cómo está hecha la página y poder ajustarlo.
