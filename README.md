# Boxd Bridge

Move films between your streaming services and [Letterboxd](https://letterboxd.com), in both directions:

- **Streaming → Letterboxd:** send your "watch later" lists to your Letterboxd watchlist in one go, instead of adding films one by one.
- **Letterboxd → Streaming:** see which films on your Letterboxd watchlist you can already stream on the services you pay for.

**Use it here:** https://pabloogooitia.github.io/boxd-bridge/

## Supported services

| Service | List page |
|---|---|
| Filmin | `filmin.es/tu-filmin/para-ver-despues` |
| Netflix | `netflix.com/browse/my-list` ("My List" row) |
| HBO Max | My Stuff › My List |
| Prime Video | My Stuff › Watchlist |
| Disney+ | Watchlist |

## Streaming → Letterboxd

1. **Install the grabber.** Drag the "Grab list" button from the page to your bookmarks bar.
2. **Grab each service.** Open your list in a desktop browser and click the bookmark. It scrolls the page (or steps through the carousel) until every title has loaded, then shows what it found.
3. **Paste into Boxd Bridge.** Copy the result and paste it into the tool. Repeat for each service; titles that appear on several services are merged.
4. **Review and export.** Fix titles, add years if you like, untick anything you don't want (TV series are unticked by default) and download the CSV.
5. **Import into Letterboxd.** From your watchlist, use the import option and upload the CSV. Letterboxd shows how it matched each title before you confirm.

## Letterboxd → Streaming

1. **Set up.** In the "Letterboxd → Streaming" tab, paste a free [TMDB API key](https://www.themoviedb.org/settings/api), pick your country and tick the services you pay for.
2. **Grab your watchlist.** Open `letterboxd.com/yourname/watchlist/` and click the same bookmark. It reads every page of the watchlist and the TMDB ID of each film, so matching is exact.
3. **Paste and check.** Paste the result and click "Check availability". You get a table of films × services and a count per service.
4. **Correct when needed.** Availability data isn't always up to date. Click a cell to mark a film as available or not by hand; your marks stay when you check again.

5. **Add them to your lists.** Drag the second bookmark, "Add to my list", to your bookmarks bar. For each service, copy its queue in Boxd Bridge, open the service, click the bookmark and paste the queue. It opens each film in a separate window, checks the title (Spanish and original title from TMDB) and clicks the service's own "add to list" button. By default it asks before each film, and "Check only" shows what it would find without adding anything. HBO Max works in the same tab instead of a separate window. When it finishes, paste the result back into Boxd Bridge: added films get a ★ and films it couldn't find are marked as not available on that service (unless nothing was reached at all, which usually means the site changed). Works on Netflix, Prime Video, HBO Max and Filmin; allow pop-ups for the service if the browser asks.

Availability data comes from [JustWatch](https://www.justwatch.com) via the TMDB API. This product uses the TMDB API but is not endorsed or certified by TMDB. A Letterboxd Pro account is not required.

## Privacy

Everything runs in your browser. The bookmarklet only reads the site you have open, and the tool keeps your lists and your TMDB key in the browser's local storage. There is no server. The only outside requests are the TMDB lookups in the "Letterboxd → Streaming" tab.

## When a service breaks

Streaming sites change their markup often. If the grabber finds no titles or picks up the wrong ones, click **"Copy diagnostics"** in its panel. It copies a snippet of the page structure that can be used to fix the grabber.

## Languages

The interface is available in English and Spanish (EN / ES toggle at the top right). The grabber uses the language that was selected when you dragged it to your bookmarks bar.

---

## Español

Mueve películas entre tus plataformas y Letterboxd, en los dos sentidos: pasa tus listas de "ver más tarde" de Netflix, Prime Video, HBO Max, Disney+ y Filmin a tu watchlist de Letterboxd de una vez, o descubre qué películas de tu watchlist ya puedes ver en los servicios que pagas.

**Úsala aquí:** https://pabloogooitia.github.io/boxd-bridge/ (pulsa **ES** arriba a la derecha para verla en castellano).

1. **Instala el capturador.** Arrastra el botón "Capturar lista" a la barra de marcadores.
2. **Captura cada servicio.** Abre tu lista en el ordenador y pulsa el marcador. Recorre la página o el carrusel hasta cargar todos los títulos.
3. **Pega en Boxd Bridge.** Copia el resultado y pégalo en la herramienta. Repite con cada servicio; los duplicados se juntan.
4. **Revisa y exporta.** Corrige títulos, añade años si quieres, desmarca lo que no toque (las series vienen desmarcadas) y descarga el CSV.
5. **Importa en Letterboxd.** Desde tu watchlist, usa la opción de importar y sube el CSV. Letterboxd te enseña cómo ha emparejado cada título antes de confirmar.

**Letterboxd → Streaming:** en esa pestaña pega una clave gratuita de TMDB, elige país y servicios, captura tu watchlist con el mismo marcador desde `letterboxd.com/tunombre/watchlist/` y pulsa "Consultar disponibilidad". Si JustWatch se equivoca, pulsa la casilla para corregirla a mano. Después, con el segundo marcador ("Añadir a mi lista"), copia la cola de cada servicio, ábrelo, pulsa el marcador y pega la cola: busca cada película, comprueba que es la correcta y pulsa el botón de añadir del propio servicio (por defecto te pregunta antes de cada una, y con "Solo comprobar" ves qué encontraría sin añadir nada). HBO Max funciona en la misma pestaña. Funciona en Netflix, Prime Video, HBO Max y Filmin. Datos de disponibilidad de JustWatch vía TMDB; no hace falta Letterboxd Pro.

Todo funciona en tu navegador: no hay servidor, y lo único que sale fuera son las consultas a TMDB. Si un servicio cambia su web y el capturador falla, pulsa **"Copiar diagnóstico"** en su panel para ver cómo está hecha la página y poder ajustarlo.
