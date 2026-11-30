# 🎬 Reel Log

**Every movie and show you've watched, stamped and filed as a ticket stub.**

**Live demo:** [devfmshad.github.io/reel-log](https://devfmshad.github.io/reel-log/)

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Features

- **Log a title in one step.** Type it and it becomes a movie or series stub.
- **Seasons stack.** Logging another season of a show adds it to the same ticket.
- **Real artwork.** With a free [TMDb](https://www.themoviedb.org/) API key, posters, release years, genres and a short synopsis are filled in automatically. Without a key, titles are still saved.
- **Private by design.** Everything, including your API key, is stored in your browser's `localStorage`. There's no backend and no account.
- **One file, zero dependencies.** It's a single `index.html` with no build step.

## Run locally

Open `index.html` in a browser. That's it.

To get posters, click **TMDb API key** and paste a key from themoviedb.org → Settings → API.
