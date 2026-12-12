# TV Show Explorer (TVmaze API)

A small web interface for exploring TV series with the [TVmaze API](https://www.tvmaze.com/api). Every feature leads to one specific series, identified by its **TVmaze show ID** (the key), through the endpoint `/shows/{id}`.

![A show's page](screenshots/show-page.png)

## Purpose

I built TV Show Explorer, a small website that runs in the browser and uses the TVmaze API to look up information about TV series. Someone can search for a show by its name, or type its TVmaze ID, and open a page for that specific series showing its poster, genres, rating, years on air, channel and summary, together with a table of its seasons and its main cast. They can also save the shows they like as favourites, which the browser remembers the next time they open the site, so they can quickly come back to them.

Features:
- **Open a series by its ID**: type an ID (e.g. `431` = Friends) or open a link like `?id=82`
- **Search by name**: results as poster cards; each card opens the series by its ID
- **Series page**: poster, genres, rating, status, years, channel, language, runtime, summary and official website
- **Seasons and cast** for each series
- **Favourites**: saved in the browser and kept after closing it
- **Clear error messages** when there is no internet, the ID does not exist, or too many requests are made

## Data collection

All data comes live from the public **TVmaze API** (`https://api.tvmaze.com`). It needs **no API key and no login**, so the project has no credentials to configure or protect.

| Endpoint | Used for |
|---|---|
| `/shows/{id}?embed[]=seasons&embed[]=cast` | One specific series by its ID, with its seasons and cast in the **same** request |
| `/search/shows?q={name}` | Searching by name (TVmaze returns up to 10 matches) |

- Requests are made from the browser with `fetch` and `async`/`await`.
- Using `embed` gets the show, seasons and cast in **one** request instead of three. That is faster and stays well within TVmaze's rate limit (about 20 requests per 10 seconds).
- The search text is encoded with `encodeURIComponent`, so names with spaces, `'` or `&` work.
- **What is sent to TVmaze:** only the show ID being opened and the text typed into the search box. Posters and cast photos are loaded directly from TVmaze's image server. Favourites are never sent anywhere.
- **Data from the API is treated as untrusted:** it is always inserted with `textContent`; `innerHTML` is only used with an empty string to clear a section, never to insert API content. The HTML summary is converted to plain text with `DOMParser` without running it, and the official-website link is only shown if it starts with `http://` or `https://`.

![Search results](screenshots/search.png)

## Data persistence

- **What is stored:** only the user's **favourites**, in the browser's `localStorage` under the key `favourites`. Each favourite holds the show's **ID**, **name** and **poster URL**, e.g. `[{"id":431,"name":"Friends","image":"https://..."}]`.
- **Why only this:** the favourites list can be displayed without any API requests. Clicking a favourite then loads the full, up-to-date details by ID.
- **What is not stored:** show details, seasons and cast. They are fetched live each time, so they are always current, and no database is needed.
- **Robustness:** stored data is not trusted blindly. If it is corrupted or edited by hand, the app ignores invalid entries (an ID must be a whole number) and starts with an empty list instead of crashing.
- **Where:** only in this browser on this computer. Nothing is sent to a server other than the requests to TVmaze.

![Favourites saved in localStorage](screenshots/local-storage.png)

## User interaction

1. **Search by name:** type a name (e.g. *office*) and press **Search**. Click a card to open that series (**Ctrl + click** opens it in a new tab).
2. **Open by ID:** type a TVmaze ID (numbers only, e.g. `431`) and press **Open show**. The ID appears in the page address (`?id=431`), so the page can be bookmarked, shared or refreshed. The browser's **Back** and **Forward** buttons work.
3. **Explore a series:** read the details, scroll down for the **seasons** table and the **cast**.
4. **Favourites:** click **☆ Add to favourites** on a series page. It appears under **My favourites** at the top. Click **★ Remove from favourites** to remove it.
5. If something goes wrong, the page explains it: no internet, an ID that does not exist, or too many requests.

![Seasons and cast](screenshots/seasons-cast.png)
![Favourites](screenshots/favourites.png)
![An error message](screenshots/error.png)

## Setup

**Requirements:** a modern browser (developed in Google Chrome) and an internet connection. There are **no dependencies to install, no build step, no configuration and no API keys**. Python is only used to run a simple local web server.

1. Clone the repository and go into this folder:
   ```bash
   git clone https://github.com/depauwanna-afk/final-assignment.git
   cd final-assignment/tvmaze
   ```
2. Start a local web server:
   ```bash
   python -m http.server 8000
   ```
   On Windows, `py -m http.server 8000` also works if the `python` command is not found.
   
3. Open **http://localhost:8000** in your browser. Stop the server with **Ctrl + C**.
    (Use `localhost`. The `http://[::]:8000/` address that Python prints does not open in the browser.)

A local server is used instead of opening `index.html` directly, so the page behaves like a real website (for example with the `?id=` address and `localStorage`).

### Files

| File | Role |
|---|---|
| `index.html` | Page structure: forms, favourites, search results, show details, TVmaze credit |
| `style.css` | Layout and styling (card grids, responsive details layout) |
| `script.js` | All behaviour: API requests, display, search, favourites, error handling |

## Learning

### What I learned

- **How an API identifies a specific item.** Every show in TVmaze has a unique ID. Changing only the number in `/shows/{id}` returns a completely different series (431 is *Friends*, 82 is *Game of Thrones*). That ID became the key of my whole app: in the endpoint, the ID box, the page address and the favourites.
- **Organising code by responsibility.** I split the code into functions that **get** data (`fetchShow`, `searchShows`), **display** it (`renderShow`, `renderSeasons`, `renderCast`) and **combine** them with loading and error handling (`loadShow`). That made bugs easier to locate and let me reuse functions.
- **Treating API data as untrusted.** The summary from TVmaze is HTML, so I converted it to text with `DOMParser` instead of using `innerHTML`, and I only show links that start with `http(s)://`. I also only accept digits in the ID box.
- **Working with the page address.** `URLSearchParams` reads `?id=`, and `history.pushState` updates it without reloading, so every show has its own link and Back/Forward work.
- **Being efficient with requests.** `embed` gets the show, seasons and cast in one request, which is kinder to the API's rate limit.
- **Handling errors in one place.** All requests go through `fetchJson`, and `errorMessage` turns each kind of failure (offline, 404, 429) into a message the user can act on. I tested the offline case with DevTools' network throttling.

### A challenge I encountered and how I approached it

After adding the code to fetch my first series, the page stayed stuck on "Loading…" and nothing appeared. I realised that "Loading…" came from my HTML, which meant my JavaScript wasn't running at all, so the problem wasn't the API. I checked, in order: that the file was saved, that the browser wasn't using an old cached copy of `script.js` (a hard refresh with Ctrl + Shift + R), and that the last line calling `loadShow(431);` was there, because defining functions does nothing until a line actually calls them. After that the show appeared.

## Limitations and assistance

### Limitations

- **Search shows at most 10 results**, because that is all the TVmaze search endpoint returns.
- **Only the first 12 cast members** are shown, and there is no list of individual episodes per season.
- **Favourites are stored only in this browser** on this computer. They are not synced and are lost if the browser data is cleared.
- **The "too many requests" (429) message is handled but was not tested**, because it requires more than about 20 requests in 10 seconds.
- **The app runs locally** and is not published online.
- Tested only in Google Chrome on Windows.

### Assistance

- **AI tools:** I used Claude (Anthropic) as a tutor throughout this project. It explained each concept step by step (API endpoints, `fetch`, safe handling of API data, URL parameters, `localStorage`, error handling), provided example code for each step, which I added to my files and tested myself, and helped me understand problems when I got stuck. It also helped me draft parts of this README from a learning log of my own questions and problems, which I reviewed and edited.
- **Data:** all show data comes from [TVmaze](https://www.tvmaze.com), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The page credits TVmaze in its footer. This project is not affiliated with TVmaze. The posters and cast photos (in the app and in the screenshots) also come from the TVmaze API; TVmaze has stated that crediting it as the data source, with a link, is sufficient for these images.
- No other tutorials or external code were used.

