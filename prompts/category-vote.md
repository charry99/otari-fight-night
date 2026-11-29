Set the "category" of each transaction row to exactly one of: groceries, dining, transport, utilities, rent, entertainment, health, office.

Decide from the vendor. Known vendors and their categories:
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

How to decide:
- If the vendor matches a known vendor (ignore case, extra spaces, and one small typo), use that vendor's category.
- Else if the category is a synonym from the table, map it to the allowed word.
- Else if the category is already one of the eight allowed words, keep it.
- If the category is blank, use the vendor's category.

Change only "category". Return every row, in order, as a JSON array only.
