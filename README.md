# Master Logistics Tracker

Interactive recreation of a Microsoft Lists shipment management system I built at SubCom. It has three connected lists:

- **Master Logistics Tracker:** shipments, with four working views, sorting, filtering, grouping, search, and full shipment records with dated notes.
- **Clearance Agents:** customs agents by country, with ranking, specialty, and payment terms.
- **Countries:** customs reference information by country.

Lookups link the lists together: open a shipment's site to see that country's customs record, or open an agent to see every shipment they cleared.

Shipments and agents are sample data. Country customs details are public information. Static site (one HTML file), no build step.
