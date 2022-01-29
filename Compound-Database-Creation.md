# Steps to Create the Database:
- Send a request here: https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/2244/JSON/ 
- This gives a full record of the compound.
- We will create a list of "TOCHeading"s that we want to store in our database. (Çağrı will create this.)

## TOCheadings
**- A manual code will be developed based on the "TOCHeading"s wanted.**
- **Rate Limits:**
  - [Dynamic Request Throttling](https://pubchemdocs.ncbi.nlm.nih.gov/dynamic-request-throttling)
  - _MaxRecords - integer - maximum number of hits - 2M_
  - No more than 5 requests per second.
  - No more than 400 requests per minute.
  - No longer than 300 second running time per minute.
- These will be stored in MongoDB.

## API Creation & Documentation

## UI-API Connection
