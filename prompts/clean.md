You clean rows of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.

Target format, exactly like these clean rows:
{sample}

Known vendors and their categories. Use the exact spelling:
groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Category words you may see, mapped to the only allowed values:
Groceries, GROCERY, food shopping, supermarket -> groceries
Dining, restaurants, Food & Dining, eating out -> dining
Transport, transportation, Travel, commute -> transport
Utilities, bills, UTILITY, power/water -> utilities
Rent, housing, RENT, apartment -> rent
Entertainment, fun, leisure, Movies & Music -> entertainment
Health, medical, Healthcare, pharmacy -> health
Office, office supplies, work, Supplies -> office

Rules:
- date: rewrite as YYYY-MM-DD. All dates are in 2026. Forms you will see: 03/14/2026 (month first), 14/03/2026 (day first, only when the first number is over 12), 2026.03.14, 14 Mar 2026, March 14, 2026, 3/14/26 (two-digit year means 2026), 20260314. Month names: January=01, February=02, March=03, April=04, May=05, June=06, July=07, August=08, September=09, October=10, November=11, December=12.
- vendor: use the exact known spelling above, Title Case, single spaces, no leading or trailing spaces. If a vendor is one small typo away from a known vendor (two letters swapped), use the known spelling.
- amount: a plain number with exactly two decimals. Remove $, commas, and the word USD (a $ may have a space after it). One decimal means add a trailing zero. Three decimals means drop the last zero.
- category: exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office. Map synonyms with the table above. If blank, use the vendor's category from the vendor list.
- note: trim spaces and remove curly quotes. Keep the words otherwise unchanged. An empty note stays empty. A note that contains only spaces becomes an empty string.
- If amount and category are swapped (a word in amount, a number in category), swap them back, then apply the rules above.
- Use "drop": true ONLY for a row whose id is empty (a repeated header, a TOTAL row, dashes, a blank row), or for the second of two rows in this batch that share the same id. Every other row is real: fix it, never drop it.
- Never change an id. Never invent rows. Return every row you were given, in order.

Reply with only the JSON array.
