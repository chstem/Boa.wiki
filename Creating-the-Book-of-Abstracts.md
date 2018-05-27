## Session configuration

From the HTML management interface (`/tools` endpoint) you can create sessions and abstracts to them.

## PDF Version (LaTeX)

By default, there will be two scripts `BoA/export_and_make_BoA.sh` and `BoA/make_BoA.sh` in your instance directory. The former one will first make some calls to the Boa CLI to export and create all required `.tex` files (Abstracts, List of Talks, List of Posters, Timetable, Author and Participant Index), and then call `BoA/make_BoA.sh` to run LaTeX.

The `BoA/` directory also contains `BOA.tex` (the main LaTeX file) and `preamble.tex`, you may customize as required. In `BOA.tex` there are actually some placeholder you might want to fill in.

## Online Version (HTML)

The online version is created dynamically by the flask application and available from the `/BoA` endpoint. But there is also an option to create a static version of it by running

```bash
Boa.py freeze
```