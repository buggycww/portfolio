# Renee Chin — Portfolio

Personal portfolio website showcasing my work in gameplay programming, game development, and programming tools.

Built from scratch using HTML, CSS, and JavaScript.

## Stack

- HTML, CSS, JavaScript
- Responsive layout
- Reduced-motion support
- Local images, videos, and résumé PDF
- YouTube embeds for gameplay videos
- Custom JavaScript for project filtering, navigation, animations, and image lightboxes

## Preview locally

The site can be previewed locally using Python's built-in HTTP server:

```bash
python -m http.server 8000
```

Open <http://localhost:8000>in a browser.

It's best to run the site through a local server rather than opening index.html directly. YouTube embeds don't work properly from `file://` (error 153), so the pages will display a poster image with a link to YouTube instead. The actual embedded player works when served over HTTP or HTTPS.

## Design

The site uses a dark colour scheme with purple, beige, and green as its main highlight colours.

| CSS Variable | Value | Use Case |
|---|---|---|
| `--background` | `#0e0d12` | the page |
| `--card` | `#1c1c20` | boxes on the page: cards, ticker, About and Contact sections |
| `--card-2` | `#232327` | boxes inside boxes, e.g. the quick-facts card |
| `--border` | `#26252a` | hairlines and box edges |
| `--foreground` | `#b9b9bb` | all main text |
| `--muted-foreground` | `#9f9fa2` | secondary text |
| `--primary` | `#9d85c8` | buttons, highlighted boxes, active filters |
| `--secondary` | `#c8b794` | complement: display italics, badges, card meta |
| `--accent` | `#a2d892` | icons, numbers, eyebrow labels, quote rules, small highlights |

## Adding a project

1. Add a project image to `assets/img/`.
2. Copy a `<a class="project-card archive-card">` block in `work.html`, and the same card in
   `index.html` (if intended to display as selected project).
3. Set `data-category` to one or more of `games`, `professional`, `tools`, separated by blank space.
4. Update the `.filter-count` and `.archive-count` text. The filter code counts visible cards.
5. Create a new HTML page by referencing an existing page in `work/`. Link both cards to it.
6. Point the previous project's `case-next` link at the new page.

All project pages follow the same general layout:
- Project title, number, and project information.
- Gameplay video or demo, when available.
- Project overview and description.
- Features and relevant links.
- Screenshots or other visual material.
- Link to the next project.

The video section can be removed using case-split--no-video when a project doesn't have a video.

## Notes

- Stills in `assets/img/yt/` are frames taken from the corresponding project videos. These can be replaced with higher-resolution screenshots when available.
- The interactive point quadtree visualiser has its own script in `js/quadtree.js`.
- The homepage shows six selected projects; `work.html` lists the full archive.

## Links
- Email: reneecww@icloud.com
- GitHub: [github.com/buggycww](https://github.com/buggycww)
- itch.io: [buggycww.itch.io](https://buggycww.itch.io)
- YouTube: [YouTube](https://www.youtube.com/@pixel.buggycww)
