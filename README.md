# SwissCHI website prototype: Base

This is a prototype for the board of the Swiss ACM SIGCHI Chapter. Click through it to decide which of its features you want for the new website. The official site is still <https://swisschi.acm.org>.

**Open the prototype:** <https://chatchavan.github.io/swisschi-site-prototype-base/>

## What it explores

1. **A minimal theme.** All current pages with their real text, in a quiet design with few colors. It works on phones and by keyboard.
2. **A form for submitting news and events.** Anyone with a GitHub account can fill it in.
3. **Research groups that maintain their own entries.** Each group has its own file and its own "Edit this page" link.

## What to try

### Submit news or an event

Open **News & Events** and click *Submit it with our form on GitHub*. The form asks for a title, text, date, location, link and pictures. A submission becomes an "issue", a public message in this repository where the board can ask questions.

A submission does not appear on the website by itself. A board member adds it:

- An event becomes a file in [`_events`](_events). It moves from "Upcoming events" to "Past events" by itself when its day is over.
- A news item becomes a file in [`_news`](_news). It gets its own page and is listed under its year.

The easiest way is to copy an existing file in the same folder and change the text.

### Edit a group's entry

Open **Groups** and click *Edit this page* next to any group. GitHub opens the file of that group. Group members who are not on the board get their own copy, change it there and send it back as a "pull request". Nothing goes online until a board member clicks **Merge pull request**.

The first paragraph of the Groups page links to a [tutorial](docs/edit-your-group-page.md) written for people who have never used GitHub. It also explains how to add a new group.

The Groups page is put together from the files in [`_groups`](_groups) and sorted by institution.

## Questions for the board

- Is it acceptable that people need a GitHub account to submit news or edit their group? Email remains possible for everyone else.
- Who checks submissions and group changes, and how quickly?
- News items are now separate pages, listed by year. Do you prefer this to the single long page of the current site?

## What differs from the current site

- The Ubiquitous Computing Research Group is listed under the University of Italian Switzerland, as its own text says. The current site shows it below Rapperswil.
- Two photos (Lugano 2025 and Yokohama 2025) are missing because the originals are no longer available.
- Links that pointed to the wrong address were corrected. Section headings without any text were left out of the privacy policy.
- The privacy policy still describes comments, logins and cookies of the current WordPress site. This prototype has none of these, so the text needs a new version before launch.
- The names and election date on the Chapter page are unchanged from the current site. Please check them.

## Changing the look or making a copy

- All colors are in [`assets/css/colors.css`](assets/css/colors.css).
- The site name, the repository name and the web path are at the top of [`_config.yml`](_config.yml). All "Edit this page" and form links follow from them.

The typeface is [Familjen Grotesk](https://github.com/Familjen-Sthlm/Familjen-Grotesk), used under the [SIL Open Font License](assets/fonts/OFL.txt).
