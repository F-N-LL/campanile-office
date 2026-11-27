# campanile-office

The public site of the Campanile Mac app (`web/`: landing page, privacy policy
and terms in English and Spanish) and the daily texts of the traditional Roman
Office (Rubrics 1960) in English and Latin that the app downloads:

    https://f-n-ll.github.io/campanile-office/            (site)
    https://f-n-ll.github.io/campanile-office/es/         (Spanish)

    https://f-n-ll.github.io/campanile-office/v1/<en|la>/<YYYY-MM-DD>.json

`publish.yml` checks out a pinned commit of
[Divinum Officium](https://github.com/DivinumOfficium/divinum-officium) (MIT),
renders eight hours a day with its Perl engine (`tools/render.sh`), reduces the
HTML to the reader markup (`tools/pack.py`) and deploys the result. It runs on
every push to `main` and monthly, covering a week back and about a year ahead.
The engine runs only on CI.

Each file:

```json
{"date": "2026-10-22", "lang": "en", "title": "…", "tempora": null,
 "source": "Divinum Officium · Rubrics 1960", "ref": "<commit>",
 "hours": {"readings": "<p>…", "lauds": "…", "prime": "…", "midmorning": "…",
           "midday": "…", "midafternoon": "…", "vespers": "…", "compline": "…"}}
```

## At a glance

```mermaid
flowchart TD
  DO["Divinum Officium<br/>pinned commit, MIT"] --> CI["GitHub Actions · publish.yml<br/>every push + monthly"]
  CI --> RS["tools/render.sh<br/>Perl engine, 8 hours a day"]
  RS --> PK["tools/pack.py<br/>HTML → reader markup"]
  PK --> JS[("v1/en · la /YYYY-MM-DD.json<br/>a week back, a year ahead")]
  WEB["web/<br/>landing, privacy, terms · EN/ES"] --> GP["GitHub Pages"]
  JS --> GP
  GP --> APP["Campanile Mac app<br/>downloads the day's texts"]
```

## Texts

All texts are in the public domain: the Breviarium Romanum and the Vulgate; in
English, the Douay-Rheims Bible, the Marquess of Bute's Roman Breviary (1908),
Britt's *Hymns of the Breviary and Missal* (1922) and Stanbrook Abbey's *Day
Hours of the Church* (1921). Spanish is not published: the Divinum Officium
translation includes texts granted to that project by their owners.
