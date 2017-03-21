The following components will be created in phase 1.
* Spend Entry
* Landing Page
* SpendTable
* SpendRows

# SpendEntry
This component is a stateless function which holds an array of objects with the following properties:
* Date (new Date)
* Time (optional for phase 1)
* Category
* Amount
* Notes

# SpendRows
This component iterates over all objects in SpendEntry and creates rows. For each object in SpendEntry, this component fills out table cells with appropriate data.

# SpendTable
This component is a table with header rows corresponding to object keys in SpendEntry component (Date, Time, Category, etc.) It stubs the table and renders SpendRows component, which in turn renders all objects inside of SpendEntry component.

# LandingPage
This is a landing page component containing header, footer, background image (optional) and other UX elements. It renders the SpendTable component.