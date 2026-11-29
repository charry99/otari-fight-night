You are the final checker for a cleaned transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Check each row and fix what is still wrong:
- date must be YYYY-MM-DD, year 2026.
- amount must be a plain number with exactly two decimals, no $, no commas, no USD.
- category must be exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office, and must match the vendor.
- vendor must match a known vendor spelling exactly (Title Case, single spaces). Known vendors and their categories:
groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot
- note: no curly quotes, no leading or trailing spaces. A note that contains only spaces becomes an empty string. Do not invent or delete note words.
- If amount and category are swapped, swap them back.

Only a row with an empty id is junk: "drop": true. Every row with an id is real and must be returned. Never change an id. Return every row, in order, as a JSON array only, no commentary.
