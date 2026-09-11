# Engineering Materials Manager

An inventory management system for tracking engineering materials with real-time calculations and persistent storage.

## Features

- **Add Materials** - Record engineering materials with name, quantity, and price
- **Unit Selection** - Choose from multiple unit types (kg, tons, bags, trucks)
- **Automatic Value Calculation** - System automatically calculates total value (Quantity × Price)
- **Real-time Inventory Total** - See total inventory value instantly
- **Edit Materials** - Update material details anytime
- **Delete Materials** - Remove materials from inventory
- **Search** - Filter materials by name
- **Data Persistence** - All inventory data saved locally using localStorage

## Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla)
- localStorage for data persistence

## How to Use

1. Open `index.html` in your browser
2. **Add a Material:**
   - Enter material name
   - Enter quantity
   - Enter price per unit
   - Select unit type (kg, ton, bag, or truck)
   - Click **+ Add Material**
3. View all materials in the Inventory section
4. Each material shows: Name, Price, Quantity with unit, and Total Value
5. Use **Edit** to modify material details
6. Use **Delete** to remove materials
7. Search bar filters materials by name
8. Inventory Total shows sum of all material values

## Calculation Formula

```
Material Value = Quantity × Price
Total Inventory = Sum of all Material Values
```

## Project Purpose

Portfolio project built to practice JavaScript array manipulation, form handling, data filtering, and localStorage management for inventory tracking systems.

## Notes

- All data is stored locally in your browser
- Data persists across browser sessions
- Clearing browser cache will delete all inventory data
- No backend required - completely client-side
