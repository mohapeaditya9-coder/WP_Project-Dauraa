# Dauraa — First Time India Tour

**Dauraa** is a static HTML & CSS tourist guide website built to help first-time visitors explore India in one place. It brings together popular destinations, tourist attractions, hotels, local food, travel options with estimated costs, weather details, shopping markets, direct Google Maps links, and emergency contacts.

Built as a Second Year Computer Engineering Web Programming mini project.

**Live Site:** https://mohapeaditya9-coder.github.io/WP_Project-Dauraa/

---

## Features

### Home Page (`templates/index.html`)
- **Navigation Bar:** Quick links to Home, Tourist Places, Hotels, and About Us.
- **Image Gallery:** Preview cards for India, Mumbai, Delhi, Pune, and Goa.
- **Destination Search Form:** Search bar UI for finding places, hotels, and food (with Search and Clear buttons).
- **Overview & Key Features Table:** Highlights core guide features (Tourist Places, Hotels, Famous Food, Travel Guide, Google Maps, Weather, Shopping).
- **Explore Popular Cities:** Cards for **Mumbai**, **Delhi**, **Pune**, and **Goa** with highlights and links to city pages.
- **City-wise Hotels Comparison:** Budget (below ₹2,000), Mid-range (₹3,000–₹8,000), and Luxury (₹10,000+) stays across Mumbai, Delhi, Pune, and Goa.
- **Travel Tips:** Practical checklist for first-time visitors to India.
- **Plan Your Trip Form:** Interactive form with Name, Email, City, Traveller Type (Solo/Family/Friends), Interests, Preferred Travel Date, and Message fields.
- **Emergency Numbers:** Police (`100 / 112`), Ambulance (`108`), Fire Brigade (`101`), and Tourist Helpline (`1363`).
- **About Section & Footer:** Project summary and copyright notice (`© 2026 Dauraa`).

### Mumbai City Guide (`templates/mumbai.html`)
- **About Mumbai** overview and banner image.
- **15 Popular Places listed**, including detailed tables with ratings, entry fees, best times, durations, travel options, and Google Maps / directions links:
  - *Top 5 with images:* Gateway of India, Marine Drive, Juhu Beach, Elephanta Caves, and Chhatrapati Shivaji Maharaj Terminus (CSMT).
  - *9 more attractions:* Haji Ali Dargah, Siddhivinayak Temple, Girgaon Chowpatty, Bandra-Worli Sea Link, Global Vipassana Pagoda, Sanjay Gandhi National Park, Kanheri Caves, Hanging Garden, and Nehru Science Centre.
- **Top 5 Hotels with images:** Taj Mahal Palace, The Oberoi Mumbai, Trident Nariman Point, JW Marriott Juhu, and ITC Grand Central.
- **10 Famous Foods with images & map links:** Vada Pav, Pav Bhaji, Bhel Puri, Bombay Sandwich, Misal Pav, Pani Puri, Kebabs, Bombay Ice Gola, Falooda, and Kulfi.
- **Travel Information & Local Transport:** Flight, Train, Bus, Cab estimates plus Metro, Local Train, BEST Bus, Auto, Taxi, and app cabs.
- **Weather, Shopping Places, Culture & Heritage, Major Festivals, Estimated Budget (₹3,500–₹14,000+/person), Emergency Contacts, Travel Tips, and Useful Links.**

### Delhi City Guide (`templates/delhi.html`)
- **About Delhi** overview and banner image.
- **15 Popular Tourist Attractions** in structured tables with ratings, entry fees, best times, durations, travel options, and Google Maps links:
  - India Gate, Red Fort, Qutub Minar, Lotus Temple, Humayun's Tomb, Akshardham Temple, Jama Masjid, Raj Ghat, Rashtrapati Bhavan, Chandni Chowk, Connaught Place, Lodhi Garden, National Museum, Agrasen Ki Baoli, and Purana Qila.
- **Top 5 Hotels:** The Leela Palace, Taj Palace, ITC Maurya, The Imperial, and Hyatt Regency.
- **10 Famous Foods:** Chole Bhature, Butter Chicken, Paratha, Chaat, Gol Gappe, Kebabs, Rajma Chawal, Momos, Jalebi, and Lassi.
- **Travel Information & Local Transport:** Flight, Train, Bus, Cab estimates plus Delhi Metro, DTC Bus, Auto Rickshaw, Taxi, and Uber/Ola.
- **Weather, Shopping Places, Culture & Heritage, Major Festivals, Estimated Budget (₹3,800–₹16,000+/person), Emergency Contacts, Travel Tips, and Useful Links.**

---

## Project Structure

```text
WP_Project-Dauraa/
├── index.html                  # Root redirect to templates/index.html (for GitHub Pages)
├── README.md                   # Project documentation
├── templates/
│   ├── index.html              # Home page (Dauraa)
│   ├── mumbai.html             # Mumbai city guide
│   └── delhi.html              # Delhi city guide
└── static/
    ├── style.css               # Shared stylesheet for the home page
    └── images/
        ├── home/               # Home gallery & city card images (5 PNGs)
        ├── delhi/              # Delhi banner image (1 PNG)
        └── mumbai/
            ├── mumbai_banner.png
            ├── places/         # Mumbai attraction images (6 PNGs)
            ├── hotels/         # Mumbai hotel images (5 PNGs)
            └── food/           # Mumbai food images (10 PNGs)
```

---

## Tech Stack

- **HTML5** — Semantic page structure, tables, lists, forms, and links
- **CSS3** — Shared styling via `static/style.css` (navigation flexbox, card sections, tables, typography, warm gold/brown theme)
- **GitHub Pages** — Static site hosting

---

## Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/mohapeaditya9-coder/WP_Project-Dauraa.git
   ```
2. Open the folder and double-click `index.html` (which redirects to `templates/index.html`) or open `templates/index.html` directly in any web browser.

---

## Deployment (GitHub Pages)

The site is hosted directly from the `main` branch via GitHub Pages.

- Root `index.html` redirects visitors immediately to `templates/index.html`.
- All asset paths inside `templates/index.html` use relative paths (`../static/...`) so CSS and images load properly under the `/WP_Project-Dauraa/` subpath.

---

## Known / Planned Improvements

- Add dedicated pages for **Pune** (`templates/pune.html`) and **Goa** (`templates/goa.html`) — currently linked from the home page.
- Add the 15 attraction `.jpg` images referenced in `templates/delhi.html` under `templates/images/` (or update paths to `static/images/delhi/`).
- Wrap the `#Travel Tips` section in `templates/index.html` inside a `<section>` tag so it shares the white card spacing.
- Fix minor HTML syntax tags in `templates/mumbai.html` and add CSS units (`px`) to `margin: 10;` in `static/style.css`.
- Add client-side JavaScript for live destination search and form submission handling.

---

## Contributors

- **Aditya Avinash Mohape** ([@mohapeaditya9-coder](https://github.com/mohapeaditya9-coder))
- **Prajwal Mote** ([@prajwalmote49](https://github.com/prajwalmote49))
