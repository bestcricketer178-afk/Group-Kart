<div align="center">

  <h1>🛒 Multi-Store Group Cart</h1>
  <p><b>Split the Bill, Not the Friendship — Hostel & Roommate Edition.</b></p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
  [![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS%20v3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
  [![Realtime State](https://img.shields.io/badge/Realtime-Storage_Event_Sync-3FA76B)](https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event)

  <br />

  <a href="#-key-features">Key Features</a> •
  <a href="#-live-prototype">Live Prototype</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-bill-splitting-algorithm">Bill Splitting Logic</a>

</div>

---

## 📽️ UI Preview

| 🎟️ Paper Receipt Design & Multi-Store Grid | 🧮 Proportional Bill Breakdown |
| :---: | :---: |
| <img src="https://via.placeholder.com/600x350/20281F/F7F4EA?text=Hostel+Edition+Store+Grid" width="100%" alt="Store Grid" /> | <img src="https://via.placeholder.com/600x350/F7F4EA/20281F?text=Itemized+Proportional+Split" width="100%" alt="Bill Split" /> |

---

## 🔥 Key Features

- **🎟️ Vintage Paper Ticket Aesthetic:** Designed with a custom retro tactile receipt aesthetic featuring perforation edges, live status stamps, and store category tags.
- **⚡ Instant Cross-Tab Realtime Sync:** Built with tab-isolated session state (`sessionStorage`) and cross-tab broadcasts (`localStorage` storage events) so two browser windows act as distinct roommates joining the same room live without requiring a complex WebSocket setup.
- **🧮 Proportional Bill Splitter:** Calculates subtotal per person while proportionally allocating taxes and delivery fees based on each roommate's individual subtotal share.
- **🏪 Multi-Store Inventory:** Supports items from Campus Mart, Cafe 99, Fresh Basket, and Stationery Hub in a single shared cart session.
- **🤖 Interactive Demo Mode:** Includes a built-in simulated roommate bot generator that adds items to the cart in real-time for instant solo testing and demonstration.
- **🔐 Lock & Checkout:** Host-controlled cart locking to finalize orders and print the itemized settlement summary.

---

## 🛠️ Tech Stack & Architecture

- **Frontend:** HTML5, Modern Vanilla JavaScript (ES6+), Tailwind CSS
- **Typography:** Google Fonts (`Outfit`, `Space Mono`)
- **Icons:** Inline SVG micro-icons (Lucide set)
- **State Engine:** Browser `localStorage` (Room State) + `sessionStorage` (Per-Tab Identity) + `StorageEvent` Listener (Realtime Sync)
