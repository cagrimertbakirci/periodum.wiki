# Background Information
This Wiki is about creating a compound database obtained from [PubChem](https://pubchem.ncbi.nlm.nih.gov/), an open data source.

## Compounds, NOT Substances!
There are two main types of data in PubChem that we are interested in:
* **Substances:** These are chemical information submitted to PubChem from more than 1 source. They may be repetitive and disorganized. There are [277,335,999 (277M)](https://pubchemdocs.ncbi.nlm.nih.gov/statistics) of these substances.
* **Compounds:** These are PubChem chemicals combed through the substances submitted and that are [standardized](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4702940/#SEC3-2). There are [110,376,731 (110M)](https://pubchemdocs.ncbi.nlm.nih.gov/statistics) compounds. These are identified with a **[PubChem Compound ID (CID)](https://evrimagaci.org/public/content_media/318681a4ed6cb2ca971b985988df56c3.png)** number. For example, CID=2244 belongs to [Aspirin](https://pubchem.ncbi.nlm.nih.gov/compound/aspirin).

_**In Periodum, we want to use Compounds, not Substances**_, because we want the most standardized and distilled data. In other words, for this project, **we will ignore** the following data types for now:
* Substances
* BioAssays
* Targets (genes and proteins)
* Pathways
* Taxonomy
* Patents

## Target Entry Number for Database: 110M!

Due to the background info given above, we have _[110M compound entries](https://pubchemdocs.ncbi.nlm.nih.gov/statistics) that we need to scrape_ in order to build our database.

## Compound Examples

Here are some examples of these entries:
* [Aspirin](https://pubchem.ncbi.nlm.nih.gov/compound/aspirin)
* [L-phenylalanine](https://pubchem.ncbi.nlm.nih.gov/compound/phenylalanine)
* [Imatinib](https://pubchem.ncbi.nlm.nih.gov/compound/imatinib)
* [Caffeine](https://pubchem.ncbi.nlm.nih.gov/compound/caffeine)
* [Atrazine](https://pubchem.ncbi.nlm.nih.gov/compound/atrazine)
* [Malonic acid](https://pubchem.ncbi.nlm.nih.gov/compound/malonic_acid)

# Steps to Create the Database
## Ways to Download PubChem Data
There are 3 main ways to access data:
* Individual Record Download: Use [Download button](https://evrimagaci.org/public/content_media/41ed0b13eeedbfc29295b24e1fb24b8b.png) at the top right.
* Programmatic Download
  * [Power User Gateway (PUG)](https://pubchemdocs.ncbi.nlm.nih.gov/power-user-gateway)
  * [PUG-View](https://pubchemdocs.ncbi.nlm.nih.gov/pug-view)
  * [PUG-REST](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest)
* Bulk Download
  * [FTP](https://ftp.ncbi.nlm.nih.gov/pubchem/)
    * [Compound](https://ftp.ncbi.nlm.nih.gov/pubchem/Compound/CURRENT-Full/XML/): Full and incremental data dump for PubChem compounds (without annotations and 3-D conformer models).
    * [3D Compound](https://ftp.ncbi.nlm.nih.gov/pubchem/Compound_3D/):Computationally generated 3-D structures for PubChem compounds, along with other 3-D properties such as molecular volume, shape quadrupoles, shape fingerprint, etc.

## Currently Preferred Method
- Send a request here: https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/2244/JSON/ 
- This gives a full record of the compound.
- We will create a list of "TOCHeading"s that we want to store in our database. (Çağrı will create this.)

## TOCheadings
**A manual code will be developed based on the "TOCHeading"s wanted.**
- **Rate Limits:**
  - **Standard Time Limit:** PubChem has a standard time limit of **30 seconds** per web service request. If a request is not completed within the 30-second limit for any reason, a timeout error will be returned. To work around certain slower operations, one may use an ‘asynchronous’ approach, where a so-called ‘key’ is returned as a response to the initial request. This key is then used to check periodically whether the operation has finished, and, when complete, retrieve the results.
  - Request Volume Limitations:
    - No more than **5 requests per second.**
    - No more than **400 requests per minute.**
    - No longer than **300 second running time per minute.**
  - Additional Limits:
    - [Dynamic Request Throttling](https://pubchemdocs.ncbi.nlm.nih.gov/dynamic-request-throttling)
    - _MaxRecords - integer - maximum number of hits - 2M_

- **Database Choice:** [MongoDB](https://www.mongodb.com/)

## API Creation & Documentation

## UI-API Connection
