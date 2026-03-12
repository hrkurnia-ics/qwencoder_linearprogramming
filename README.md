# 🍜 Noodle Vendor Optimizer (Standalone HTML)

Single-file HTML application for instant noodle vendor optimization.

## Features

- **Zero dependencies** - Just open in browser
- **4 Raw Materials**: Terigu, Telor, Cabe, Minyak
- **5 Vendors per material** with random prices, quantities, and quality
- **Greedy optimization algorithm** (no backend needed)
- **Beautiful gradient UI** with animations

## Usage

Simply open `index.html` in any modern web browser. No installation required!

## How It Works

1. Click "Generate Vendors" to create random vendor data
2. Set your budget and target production
3. Click "Optimize Now" to find best vendor combination
4. Selected vendors will be highlighted in green
5. View cost breakdown and quality metrics

## Algorithm

Uses a greedy approach:
- For each material, calculate quality/cost ratio
- Select vendor with best ratio that fits within remaining budget
- Ensures all materials are covered within budget constraint

Perfect for quick vendor analysis without server setup!
