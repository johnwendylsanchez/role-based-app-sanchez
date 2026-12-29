<img width="2688" height="1512" alt="static file" src="https://github.com/user-attachments/assets/08d91dd2-105c-4178-82c4-7483c60de8e7" />

# Static File Item List Demo

A minimal frontend HTML page designed to be served as a static file by a backend server. It demonstrates basic client-server communication by letting users add and view items using the JavaScript **Fetch API**.

## Features

* **Add Items:** Submit new items through a form using an asynchronous `POST` request with a JSON payload.
* **Display Items:** Automatically fetches and renders the list of items on initial page load and immediately after each new submission.
* **Static File Serving:** Intended to be served alongside a backend API rather than opened directly in the browser.

## Expected Backend Endpoints

To work properly, the backend server hosting this file generally needs to expose:

* `GET /items` — Returns a JSON array of items (e.g., `["item1", "item2"]`).
* `POST /items` — Accepts a JSON body in the format `{ "item": "example" }` and stores the new item.

## Tech Stack

* **Markup:** HTML5
* **Logic:** Vanilla JavaScript (`fetch`, DOM manipulation)

## How to Run

1. Place this file in your server's static/public folder (e.g., `public/index.html`).
2. Start your backend server with the `/items` routes implemented.
3. Open the local server URL in your browser (opening the HTML file directly won't reach `/items`).
