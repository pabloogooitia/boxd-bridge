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

1. **Install the grabber.** Drag the "Capturar lista" button from the page to your bookmarks bar.
2. **Grab each service.** Open your list in a desktop browser and click the bookmark. It scrolls the page (or steps through the carousel) until every title has loaded, then shows what it found.
3. **Paste into Boxd Bridge.** Copy the result and paste it into the tool. Repeat for each service; titles that appear on several services are merged.
4. **Review and export.** Fix titles, add years if you like, untick anything you don't want (TV series are unticked by default) and download the CSV.
5. **Import into Letterboxd.** From your watchlist, use the import option and upload the CSV. Letterboxd shows how it matched each title before you confirm.

## Privacy

Everything runs in your browser. The bookmarklet only reads the page you have open, and the tool keeps your list in the browser's local storage. There is no server and nothing is sent anywhere.

## When a service breaks

Streaming sites change their markup often. If the grabber finds no titles or picks up the wrong ones, click **"Copiar diagnóstico"** in its panel. It copies a snippet of the page structure that can be used to fix the grabber.

## Note

The interface is in Spanish.
