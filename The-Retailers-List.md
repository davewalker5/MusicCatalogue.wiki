- To view a list of retailers in the database, click on the "Music > Retailers" menu item
- A page listing the retailers in the database is displayed:

<img src="https://github.com/davewalker5/MusicCatalogue/blob/main/diagrams/retailer-list.png" alt="Retailers List" width="600">

- Clicking on the trash can icon in a row will prompt for confirmation and then attempt to delete the retailer on the selected row
- Retailers that are currently "in use" (associated with an album) cannot be deleted and attempting to delete them will result in an error message being displayed
- Clicking on the "Add" button opens the retailer details editing page (see below) to add a new retailer
- Clicking on the edit icon in a row navigates to the retailer details editing page for that retailer (see below)
- Clicking on a row in the table navigates to the details viewing page for that retailer:

<img src="https://github.com/davewalker5/MusicCatalogue/blob/main/diagrams/retailer-details.png" alt="Retailer Details" width="600">

- The map is only displayed if:
  - Latitude and longitude are set against the retailer's record in the database
  - The UI configuration file contains an API key for Google Maps
- To edit the details for the current retailer, click on the "Edit" button to go to the retailer details editing page:

<img src="https://github.com/davewalker5/MusicCatalogue/blob/main/diagrams/retailer-editor.png" alt="Retailer Details" width="600">

- If checked, the "Direct from artist" check box indicates that a purchase from this retailer is essentially a purchase direct from th artist and this flag drives some of the reporting
- Clicking on the globe icon next to the postcode entry will geocode the current address and populate the latitude and longitude with the results
