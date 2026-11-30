# BolKhata — Voice-First Smart Ledger for *Kirana* Stores

**Team Leader:** Shreya Dixit  
**Project Type:** Voice-First Smart Ledger (*Udhaar* & Inventory) Prototype  

BolKhata helps Indian *kirana* store owners and micro-merchants record *udhaar* (credit), log *jama* (payments), check balances, and recover from errors using natural voice commands in Hinglish—without typing through complex menus or Indic keyboards while serving customers.

## Key Features
- **Hinglish Voice & Text Input:** Parses spoken or typed commands via Web Speech API (`hi-IN`) with an instant text input fallback.
- **Customer Name Disambiguation:** Prompts when an ambiguous name matches multiple accounts (e.g., *Ramesh Sharma* vs. *Suresh Sharma*) before updating balances.
- **Spoken Confirmations & 1-Tap Undo:** Speaks back updates and lets merchants immediately reverse accidental or misheard entries.
- **Offline-First Queue & Sync:** Queues entries when connectivity drops and syncs once back online.
- **Clean, Example-Free Mode:** Start from a blank ledger (`bolkhata_clean_prototype.html`) or test with pre-populated demo controls (`bolkhata_prototype.html`).

## Quick Start (Run Locally)
1. Clone or download this repository.
2. Open `index.html` (or `bolkhata_clean_prototype.html`) in a modern browser such as Google Chrome or Microsoft Edge.
3. Click the **Microphone** button to speak a command, or type directly into the command box and press **Send / Run**.

## Live Deployment
Hosted as a static web app via GitHub Pages (`https://<your-username>.github.io/<repo-name>/`).
