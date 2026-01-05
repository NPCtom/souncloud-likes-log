# Soundcloud Likes Log
This script allows you to list all your SoundCloud liked tracks together with the date you liked them.

## How to use

### 1. Open your Likes page

Go to:

```
https://soundcloud.com/you/likes
```

Make sure you are logged into SoundCloud.

---

### 2. Open Developer Tools

- **Mac:** `⌘ Cmd + Option + J`
- **Windows / Linux:** `Ctrl + Shift + J`

This opens the **Console** tab.

---

### 3. Paste the script

Copy the below script and paste it into the console.
```
(async () => {  let auth, cid, uid;  const seen = new Set();  const fmt = s => new Intl.DateTimeFormat("en-NZ", { day:"2-digit", month:"short", year:"numeric", timeZone:"UTC" }).format(new Date(s));  document.querySelectorAll('a.soundTitle__title').forEach(a => {    const t = (a.title || a.textContent || "").trim();    if (t) console.log("DOM:", t);  });  const cap = (url, a) => {    if (!url || !url.includes("api-v2.soundcloud.com")) return;    const u = new URL(url);    const c = u.searchParams.get("client_id");    const m = url.match(/\/users\/(\d+)\//);    if (a && c && m) { auth = auth || a; cid = cid || c; uid = uid || m[1]; }  };  const of = window.fetch.bind(window);  window.fetch = (input, init) => {    try {      const url = (typeof input === "string") ? input : input.url;      const a1 = (input instanceof Request) ? input.headers.get("authorization") : null;      let a2 = null;      if (init?.headers) {        if (init.headers instanceof Headers) a2 = init.headers.get("authorization");        else a2 = init.headers.Authorization || init.headers.authorization;      }      cap(url, a1 || a2);    } catch {}    return of(input, init);  };  const oo = XMLHttpRequest.prototype.open, os = XMLHttpRequest.prototype.setRequestHeader;  XMLHttpRequest.prototype.open = function (_, u) { this._u = u; this._h = {}; return oo.apply(this, arguments); };  XMLHttpRequest.prototype.setRequestHeader = function (k, v) { this._h[k] = v; cap(this._u, this._h.Authorization || this._h.authorization); return os.apply(this, arguments); };  while (!(auth && cid && uid)) await new Promise(r => setTimeout(r, 120));  let url = `https://api-v2.soundcloud.com/users/${uid}/track_likes?client_id=${cid}&limit=200&linked_partitioning=1`;  while (url) {    const j = await (await of(url, { headers: { Authorization: auth, Accept: "application/json" } })).json();    (j.collection || []).forEach(x => {      const t = x.track;      if (t && !seen.has(t.id)) { seen.add(t.id); console.log(fmt(x.created_at), "—", t.title); }    });    url = j.next_href;  }})();
```
Press Enter.

---

### 4. Scroll down

Scroll down on the Likes page to load them into the console.

---

### 5. View the results

Your console will begin printing lines like:

```
24 May 2025 — First song
13 Feb 2025 — Another song
```
<img width="1381" height="379" alt="Screenshot 2026-01-06 at 12 02 09 PM" src="https://github.com/user-attachments/assets/325b28a9-3247-4dfa-84d8-adcc3aaac2b0" />

The script continues until all likes have been loaded.


Note that no information is sent anywhere — everything runs on your browser.
