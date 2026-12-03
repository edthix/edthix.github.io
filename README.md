# dawillah.com

The personal website of **Edham Arief Dawillah**, a tech enthusiast
(software, cloud and data) based in Kota Kinabalu, Sabah, Malaysia. Twelve years at
[Mindvalley](https://www.mindvalley.com/), since 2014. Co-founder of
[Kinabalu Coders](https://kinabalucoders.org/) and RoboNeo.

## Design

A custom theme, **“Hyperspace, reimagined”**, built as a modern reinterpretation
of [HTML5 UP's Hyperspace](https://html5up.net/hyperspace):

- A fixed left rail with letter-spaced, numbered navigation and a gradient
  active indicator: the template's signature sidebar, rebuilt.
- A full-viewport intro with an orbital portrait, gradient display type and
  layered depth, echoing Hyperspace's full-screen hero.
- Hyperspace's violet (`#5e42a6`) and magenta (`#b74e91`) DNA, pushed into a
  deeper cosmic palette of nebulae, starlight and soft glass surfaces.
- A hand-written canvas starfield with twinkle, pointer parallax and rare
  shooting stars; drifting CSS nebulae; a fine film-grain layer.
- Space Grotesk for display, Inter for reading, JetBrains Mono for the small
  technical labels.
- Scroll reveals, gradient-underlined rail navigation, cursor spotlights on
  cards, a live Kota Kinabalu clock and copy-to-clipboard email.
- Reduced-motion support, keyboard focus styles, a skip link, inert page
  content behind the mobile menu, and responsive layouts from 320 px up.

## Stack

- Semantic HTML5 and a single hand-written CSS file (custom properties, grid,
  flexbox, gradients, masks).
- Dependency-free vanilla JavaScript for interaction and the starfield.
- No build step and no framework. Google Analytics 4 is the only third-party
  service, loaded asynchronously for aggregate traffic measurement.
- Typefaces served by Google Fonts with system fallbacks.

## Structure

```
index.html              Main single-page site
assets/css/main.css     Design system and layout
assets/js/site.js       Starfield, menu, reveals, nav spy, copy button, clock
assets/favicon.svg      Orbit mark favicon
images/avatar.jpg       Portrait
CNAME                   Custom domain (dawillah.com)
```

Earlier iterations of the site, including the Escape Velocity-era pages, are
preserved in the repository's git history.

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

The static site is published with GitHub Pages from the `main` branch and
served on **dawillah.com** via `CNAME`.

## Changelog

### 2026-12-03: Tech enthusiast refresh

- **Positioning**: changed the hero, title, fact card, journey, contact and
  footer copy from "Data Engineer at Mindvalley" to "Tech enthusiast · open
  to suggestions" (software, cloud and data). The site makes no consulting
  offer. Mindvalley is described as twelve years since 2014, with no end date.
- **Work**: added an "At Mindvalley" group of six case-study cards (data
  ingestion platform, Airflow 1 to 3 upgrades, GDPR and AI-assisted ops,
  analytics event API, learning platform and accounts, video and asset
  platform). Each card says what the platform did and what the owner
  contributed, without internal product names. The cards are not links
  because the repositories are private.
- **Side projects**: removed the public-repository cards and the "All
  repositories on GitHub" button. GitHub stays linked in the rail, the fact
  card and the contact section.
- **Journey**: split Mindvalley into Data Engineer (since 2019) and backend
  engineer (2014–2019). Added a "Now: open to suggestions" entry.
- **Stats and stack**: replaced "27 public repositories" with years at
  Mindvalley and pull requests authored. Added BigQuery, Composer, Fivetran
  and Ruby to the stack, marquee and JSON-LD. Removed `worksFor` and
  `jobTitle` from the JSON-LD.
- **Learning**: added a Learning section (05; Contact is now 06) with 20
  selected courses in four groups: data engineering and machine learning on
  Google Cloud (Coursera, linked to their verification pages), AI and RAG,
  and data platforms and governance (LinkedIn Learning). Added one sentence
  about continued learning to the About section.
- **CSS**: added a `.work-group` label, a `.project--static` card variant
  with no hover lift, and `.course-list` styles for the Learning cards.

### 2026-10-22: Hyperspace rebuild and cleanup

- **Theme** (`8d2fb77`): replaced the Escape Velocity layout with an original
  Hyperspace-inspired design: fixed rail navigation, full-viewport orbital
  hero, violet/magenta cosmic palette, glass cards, gradient display type and
  scroll-reveal rhythm.
- **Motion and atmosphere** (`8d2fb77`): added a hand-written canvas starfield
  with twinkle, pointer parallax and shooting stars, plus drifting nebulae and
  film grain. All motion respects `prefers-reduced-motion`.
- **Content** (`8d2fb77`): rewrote the site around publicly available profile
  information: Mindvalley, Kinabalu Coders, RoboNeo, six public repositories,
  a journey timeline and contact details.
- **Metadata** (`8d2fb77`): added a favicon, Open Graph and Twitter card
  metadata, Person JSON-LD, an image preload and accessible social labels.
- **Accessibility** (`8d2fb77`): added a skip link, focus styles, reduced-motion
  support, inert page content behind the mobile menu and AA-conscious contrast.
- **Privacy** (`8d2fb77`, `eb1ed1c`): removed the embedded personal Google
  Calendar page and stale X/RoboNeo links. No phone number, physical address or
  other private data is published.
- **Cleanup** (`eb1ed1c`): removed the superseded Escape Velocity-era pages,
  unused theme CSS, Fontello and Fancybox assets, and the vulnerable jQuery.
- **Deployment** (`e877719`): renamed the default branch `master` → `main`,
  repointed GitHub Pages at `main`, updated local branch tracking and
  documented the branch in this README.
- **Security**: dismissed the two jQuery Dependabot alerts as `not_used` once
  the vulnerable file had been deleted; no open alerts remain.
- **Experience correction**: updated the experience claim from “15+ years” to
  “23 years”, anchored to coding since 2003, across the hero, stats, about,
  expertise and journey sections.
- **Analytics**: added Google Analytics 4 (`G-SHN42CP9RW`) with the standard
  asynchronous gtag.js snippet, a preconnect for `googletagmanager.com`, and
  the analytics note below.

### Earlier

- `d5490f2`: previous Escape Velocity-based design, preserved in git history
  alongside the site's earlier iterations.

## Content & privacy

The site publishes only publicly available professional information: full name,
email address, city, employer, community roles and social profiles. The Mindvalley case studies describe the owner's own work
in general terms. They contain no internal ticket keys, private repository
names, cost figures, review scores or colleagues' names.

## Analytics

Google Analytics 4 (`G-SHN42CP9RW`) is loaded asynchronously from
`googletagmanager.com` for aggregate traffic measurement. It may set
first-party analytics cookies. No names, email addresses or form data are sent
to Google Analytics.

## Credits

- Theme inspired by [Hyperspace](https://html5up.net/hyperspace) by
  [HTML5 UP](https://html5up.net) (CCA 3.0). This is an original
  implementation, not the template itself.
- Typefaces: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk),
  [Inter](https://fonts.google.com/specimen/Inter) and
  [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono).
- Portraits and project facts from Edham's own public profiles.

## Contact

- Email: [edham.arief@gmail.com](mailto:edham.arief@gmail.com)
- GitHub: [@edthix](https://github.com/edthix)
- LinkedIn: [edhamarief](https://www.linkedin.com/in/edhamarief/)
