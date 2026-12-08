# SkillsUSA Web Design Competition

An archive of student team websites from our regional SkillsUSA Web Design and Development competition, 2015 to 2025, kept as they were submitted on competition day.

## Browse the sites

Open [`index.html`](index.html) in a browser. It lists every year and links to each team's website, with the team members and the movie or topic they chose.

## About the competition

SkillsUSA runs **Web Design and Development** as a team event. Two students, a designer and a developer, build a website for a client and audience described in a work order handed out on the day. The state event typically runs 4 to 6 hours, and judges look at how well the site meets the client's needs, its usability and accessibility, code quality and industry best practices, and the team's process and teamwork.

- Competition page: <https://www.skillsusa.org/competition/web-design-and-development/>
- The official rules are the **SkillsUSA Championships Technical Standards**, updated every year. They cover scope, required skills, clothing, equipment, and scoring, and they are **members only**: students and advisors sign in at [SkillsUSA Pathful](https://skillsusa.pathful.com/). The public competition page does not include them.
- State events follow the Technical Standards but may differ, so check your state director's competition update before each event.

## Our regional prompt

Since 2016 every team builds a **single-page movie website** (the 2015 prompt was a game review site called "Game Gurus"). The full prompt is in [`2016/2016-Prompt.pdf`](2016/2016-Prompt.pdf). In short:

| Area | Requirements |
| --- | --- |
| **Requirements** | Pick a movie, new or old, that has no website of its own. Build a single-page, responsive portal site. |
| **Content** | Embedded YouTube trailer, Fandango ticket link, text about the film, cast, director and studio, and images. |
| **Design** | Imagery, color, layout, and typography that suit the movie's genre. |
| **Code** | HTML for content, CSS for presentation, JavaScript for behavior, and responsive design for different screen sizes. |
| **Report** | A Word document covering the team's objectives, audience, and challenges. |

Teams are scored **1 to 4** in each of four categories: **Content**, **Visual Design**, **Code**, and **Report**.

## Repository layout

```
index.html          Central page linking every team's site
YYYY/               One folder per competition year
  <team-name>/      One folder per team: their site, images, and report (.docx)
  *-Prompt.pdf      That year's prompt, where saved
  Judging-*         Score sheets, where saved
```

| Year | Team sites | Also in the folder |
| --- | --- | --- |
| [2015](2015/) | 6 | Year page with scorecard link, scorecard spreadsheet |
| [2016](2016/) | none | Prompt, judging report, results |
| [2017](2017/) | none | Prompt |
| [2018](2018/) | 6 | Prompt, judging report card |
| [2019](2019/) | 6 | Team reports, judging report card |
| [2020](2020/) | 3 | Regional score report card |
| [2021](2021/) | 4 | Judging report card and exports |
| [2023](2023/) | 1 | |
| [2024](2024/) | 1 | Organizer notes and source files |
| [2025](2025/) | 1 | |

There was no competition entry archived for 2022.

## Adding a new year

1. Create a `YYYY/` folder and put each team in its own subfolder, for example `2026/smith-jones/`. Name the site's main page `index.html`.
2. Make sure every page ends in `.html`. Pages saved as `.txt` or with no extension open as plain text, not as a website.
3. Add the year to the year buttons and a new section of team cards in [`index.html`](index.html). Copy an existing year's section as a template.
4. Leave out personal notes, student score sheets, and any SkillsUSA material marked confidential, because this repository is public.

## Known issues

- **2020 Team IDK (Up):** the page is saved as `UP_HTML` with no extension, and `Background.html` is actually a JPEG image.
- **2021 Zimmer & Fisher (Bohemian Rhapsody):** the site was saved as `Bohemian Rhapsody.txt`.
- **Team unknown:** 2019 `Code`, `Website`, and `Website 2`, and the 2023 site, have no student names recorded.
