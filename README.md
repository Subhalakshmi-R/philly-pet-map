# Philly Pet Map

> A community resource guide for new and first-time pet owners in Philadelphia. Parks, cafes, vets, adoption centers, city rules, and emergency contacts, all pulled into one simple, mobile-friendly website instead of scattered across a dozen official pages.

![HTML5](https://img.shields.io/badge/HTML5-Markup-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Responsive-1572B6?logo=css3&logoColor=white)
![Netlify](https://img.shields.io/badge/Deployed%20on-Netlify-00C7B7?logo=netlify&logoColor=white)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-success)

---

## Overview

New pet owners in Philadelphia have to hunt across city websites, Google Maps, clinic pages, and social media just to answer basic questions: where can my dog walk, which cafes allow pets, what are the leash rules, and who do I call in an emergency. Philly Pet Map brings that information together into one organized, easy-to-read site.

The goal is not to replace official sources, but to make the important information easier to find, understand, and use. Every page links back to official Philadelphia city resources and trusted local organizations.

---

## Live Site

The site is deployed on Netlify. Replace this line with your live URL:

`https://phillypetmap.netlify.app`

---

## Highlights

- **Ten content pages plus a featured subpage**, covering the full range of new-pet-owner needs
- **Fully responsive layout** built with CSS Flexbox and media queries, designed to work well on phones since people search for pet info on the go
- **Interactive flip cards** on the Parks page that reveal etiquette tips on click, using pure CSS 3D transforms
- **Clean, consistent design system** with a single stylesheet, a bold yellow and black theme, and reusable components (cards, tip boxes, tables, quick links)
- **No frameworks or build step**, just hand-written HTML and CSS that loads instantly
- **Official resource links** on every page so information stays trustworthy and current

---

## Screenshots

### Home

The landing page introduces the site, offers quick links to every section, and highlights a featured pet tip.

![Home page](screenshots/home.jpg)

### Pet-Friendly Parks

Park listings with photos, leash reminders, safety tips, and a row of interactive flip cards for park etiquette.

![Parks page](screenshots/parks.jpg)

### Pet-Friendly Cafes

Cafes with pet-friendly outdoor seating, visiting tips, and etiquette guidance for bringing your dog along.

![Cafes page](screenshots/cafes.jpg)

### Pet Product Stores

Local and chain pet stores, a starter shopping list for new owners, and budget-friendly shopping tips.

![Stores page](screenshots/stores.jpg)

### Adoption Centers

Local shelters and rescue groups, the adoption process, and how to prepare for a new pet.

![Adoption page](screenshots/adoption.jpg)

### Pet Rules and Fines

City regulations laid out clearly, including a licensing table and links to official City of Philadelphia pages.

![Rules page](screenshots/rules.jpg)

### Emergency Contacts

24-hour emergency vets, animal control, poison control, and step-by-step guidance for a lost pet.

![Emergency page](screenshots/emergency.jpg)

---

## Pages

| Page | File | What it covers |
|---|---|---|
| Home | `index.html` | Welcome, quick links, featured tip, and section overview |
| About | `about.html` | Who the site serves and why it was created |
| Pet-Friendly Parks | `parks.html` | Parks, leash rules, safety tips, etiquette flip cards |
| Featured Park Guide | `park-guide.html` | In-depth guide to Pretzel Park (subpage) |
| Pet-Friendly Cafes | `cafes.html` | Cafes with pet-friendly outdoor seating and etiquette |
| Pet Product Stores | `stores.html` | Where to buy food and supplies, plus a starter shopping list |
| Vet Clinics | `vets.html` | General and affordable vet care, first-visit tips |
| Adoption Centers | `adoption.html` | Shelters, the adoption process, preparing for a pet |
| Pet Rules and Fines | `rules.html` | Leash laws, waste rules, licensing table, responsible ownership |
| Emergency Contacts | `emergency.html` | 24-hour vets, animal control, poison control, lost-pet steps |
| Resources | `resources.html` | Official links, maps, and seasonal pet tips for all four seasons |

---

## Tech Stack

`HTML5` · `CSS3` (Flexbox, media queries, 3D transforms) · `Netlify` for hosting

No JavaScript libraries or frameworks are used. The only scripting is a small inline click handler that toggles the flip cards.

---

## Key Features in Detail

**Responsive navigation.** A single top navigation bar links all ten pages and reflows cleanly on small screens through the stylesheet's media queries.

**Reusable component styles.** The stylesheet defines a consistent set of building blocks (intro banners, content sections, cards, tip boxes, quick-link buttons, and tables) that are reused across every page for a uniform look.

**CSS flip cards.** The Parks page uses `perspective`, `transform-style: preserve-3d`, and a `rotateY` transition to flip cards and reveal etiquette tips, with no JavaScript framework required.

**Accessibility and clarity.** Descriptive alt text on images, semantic headings, and short plain-language descriptions keep the site easy to scan and understand.

---

## Repository Structure

```
philly-pet-map/
├── index.html            # Home
├── about.html            # About the community
├── parks.html            # Pet-friendly parks (+ flip cards)
├── park-guide.html       # Featured park guide subpage
├── cafes.html            # Pet-friendly cafes
├── stores.html           # Pet product stores
├── vets.html             # Vet clinics
├── adoption.html         # Adoption centers
├── rules.html            # Pet rules and fines
├── emergency.html        # Emergency contacts
├── resources.html        # Resources and seasonal tips
├── styles.css            # Single shared stylesheet
├── images/               # Photos, icons, and the favicon
└── screenshots/          # Screenshots used in this README
```

---

## Running Locally

No build tools or dependencies are needed. Either open the file directly or serve the folder.

```bash
# Option 1: open the home page directly in your browser
open index.html        # macOS
start index.html       # Windows

# Option 2: run a simple local server (nicer for relative links)
python -m http.server 8000
# then visit http://localhost:8000
```

---

## Deployment

The site is hosted on Netlify. To deploy your own copy, connect the repository to Netlify and set the publish directory to the project root. Because the site is fully static, no build command is required.

---

## Future Work

- Add a search feature to quickly find resources across pages
- Expand listings with more neighborhoods and locations
- Add a working suggestion form so the community can submit new spots
- Include an interactive map view of pet-friendly locations

---

## Note

This site is an educational community-resource project. Business details, hours, and city rules can change over time, so the official links on each page should be treated as the source of truth.
