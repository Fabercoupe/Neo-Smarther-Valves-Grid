# ITALIANO

# Neo-Smarther-Valves-Grid 🌡️

Una griglia 3xN elegante e funzionale per monitorare tutte le valvole termostatiche della casa in un'unica schermata.

## ✨ Caratteristiche / Features
- **Colori per Zona / Zone Colors:** - 🟡 **Gold:** Soggiorno/Giorno.
  - 🟣 **Purple:** Camere da letto.
  - 🔵 **Light Blue:** Bagni.
- **Feedback Dinamico:** La card pulsa e si illumina solo quando la valvola è attiva E la caldaia centrale sta scaldando.
- **Design Compatto:** Visualizzazione ottimizzata per tablet e smartphone.
  

![Anteprima Griglia Valvole](Card%20valvole%20termostatiche.jpg)

## 🛠️ Requisiti / Requirements
Installare tramite HACS:
- [button-card](https://github.com/custom-cards/button-card)

## 🚀 Installazione / Installation
1. Copia il codice da `valves-card.yaml`.
2. Crea una card **Griglia (Grid)** nella tua dashboard.
3. Imposta `columns: 3` e `square: false`.
4. Aggiungi le card "Manuale" e incolla il codice personalizzando le entità.

> **IMPORTANTE:** Ricordati di sostituire `climate.smarther_thermostat_heater_cooler` con l'ID della tua entità termostato centrale per far funzionare le animazioni.

---

## 💖 Sostieni lo sviluppo

Se trovi utili le mie repository e vuoi sostenere il mio lavoro, puoi offrirmi un caffè tramite PayPal! Ogni contributo è molto apprezzato.

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://www.paypal.me/Fabercoupe)

---

# INGLESE

# Neo-Smarther-Valves-Grid 🌡️

A stylish and functional 3xN grid to monitor all your home's thermostatic valves in a single view.

## ✨ Features
- **Zone-Based Colors:** - 🟡 **Gold:** Living/Day area.
  - 🟣 **Purple:** Bedrooms.
  - 🔵 **Light Blue:** Bathrooms.
- **Dynamic Feedback:** The card pulses and glows only when the valve is active AND the central boiler is heating.
- **Compact Design:** Optimized visualization for both tablets and smartphones.
  

  ![Anteprima Griglia Valvole](Card%20valvole%20termostatiche.jpg)

## 🛠️ Requirements
Install via HACS:
- [button-card](https://github.com/custom-cards/button-card)

## 🚀 Installation
1. Copy the code from `valves-card.yaml`.
2. Create a **Grid** card in your dashboard.
3. Set `columns: 3` and `square: false`.
4. Add "Manual" cards and paste the code, customizing your entities.

> **IMPORTANT:** Remember to replace `climate.smarther_thermostat_heater_cooler` with your central thermostat entity ID to enable the heating animations.

---

## 💖 Support the Development

If you find my repositories useful and would like to support my work, feel free to buy me a coffee via PayPal! Every contribution is greatly appreciated and helps me keep the projects alive.

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://www.paypal.me/Fabercoupe)

---
