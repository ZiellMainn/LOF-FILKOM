# LOF-FILKOM

**An open-source lost & found system for campuses and communities.**

LOF-FILKOM helps people report lost items, report items they found, and get the two matched up automatically. It started at the Faculty of Computer Science (FILKOM), Universitas Brawijaya, but it is built so any campus, office or community can adapt it.

**Live demo:** https://ziellmainn.github.io/LOF-FILKOM/

> The current version is a front-end demo. Data is stored in your browser (`localStorage`), so reports stay on your device and disappear if you clear browser data.

## Why

Lost items on campus usually end up in scattered group chats, where posts get buried in minutes and many things never find their owner. LOF-FILKOM puts every report in one place, matches lost and found reports for you, and keeps a clear record of who picked up what.

## Features

- **Report lost or found items** with a two-step form: name, category, location, time, description and an optional photo (JPG or PNG, up to 3 MB).
- **Automatic matching.** New reports are compared with existing ones, and possible matches get a score from 0 to 100.
- **Private details.** Identifying descriptions are visible only to staff and the reporter, so items can't be claimed by guessing.
- **Staff verification.** Staff review match candidates and approve claims before an item is handed over.
- **Status tracking.** Every report moves through clear stages: *Reported → Matched → Verified → Picked up*.
- **Search and filters** by keyword, category, location and status.
- **Summary dashboard** for student affairs leadership to see report totals and history.
- **Role-based views** for the academic community (students and lecturers), student affairs staff, and student affairs leadership.
- **Interactive 404 page** ("Lost at Sea"): shake the aquarium, try winter mode, and break the ice.

## Tech stack

- Plain HTML, CSS and JavaScript in a single `index.html`, with no framework and no build step
- Hash-based routing (`#/cari`, `#/lapor`, `#/status`, `#/rekap`, `#/verifikasi`)
- `localStorage` for demo data
- Hosted on GitHub Pages

## Getting started

```bash
git clone https://github.com/ZiellMainn/LOF-FILKOM.git
cd LOF-FILKOM
# open index.html in your browser, or serve the folder:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```
LOF-FILKOM/
├── index.html   # the whole app: markup, styles and scripts
├── 404.html     # interactive "Lost at Sea" error page
├── README.md
└── LICENSE
```

## Roadmap

- [ ] Real backend and database so reports are shared between users
- [ ] Email or push notifications when a match is found
- [ ] English interface and language switcher
- [ ] Configurable categories and locations so other campuses can reuse it
- [ ] QR posters for drop-off points

## Contributing

Contributions are welcome, whether it's a bug report, an idea or a pull request.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-idea`
3. Commit your changes: `git commit -m "Add your idea"`
4. Push the branch and open a pull request

Not sure where to start? Check the [issues](https://github.com/ZiellMainn/LOF-FILKOM/issues) page.

## Author

Built by **Falisha Quinara**, Informatics student at Universitas Brawijaya.
[GitHub](https://github.com/ZiellMainn) · [LinkedIn](https://www.linkedin.com/in/falisha-quinara-1430ba364/)

## License

Released under the [MIT License](LICENSE).
