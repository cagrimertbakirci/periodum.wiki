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

# Ways to Download PubChem Data
There are 3 main ways to access data:
* Individual Record Download: Use [Download button](https://evrimagaci.org/public/content_media/41ed0b13eeedbfc29295b24e1fb24b8b.png) at the top right.
* Programmatic Download
  * [Power User Gateway (PUG)](https://pubchemdocs.ncbi.nlm.nih.gov/power-user-gateway)
  * [PUG-View](https://pubchemdocs.ncbi.nlm.nih.gov/pug-view)
  * [PUG-REST](https://pubchemdocs.ncbi.nlm.nih.gov/pug-rest)
* Bulk Download
  * [FTP](https://ftp.ncbi.nlm.nih.gov/pubchem/)
    * [Compound](https://ftp.ncbi.nlm.nih.gov/pubchem/Compound/CURRENT-Full/XML/): Full and incremental data dump for PubChem compounds (without annotations and 3-D conformer models).
    * [3D Compound](https://ftp.ncbi.nlm.nih.gov/pubchem/Compound_3D/): Computationally generated 3-D structures for PubChem compounds, along with other 3-D properties such as molecular volume, shape quadrupoles, shape fingerprint, etc.

## Difference Between PUG-View vs. PUG-REST

PUG-View can be easily confused with PUG-REST. Although both PUG-View and PUG-REST are REST-like interfaces, they aim to serve distinct kinds of data in general. PUG-REST primarily provides access to data that can be readily structured, such as computed properties of compounds, activity data for assays, associations (cross-references) between PubChem records and other resources, and so on. On the other hand, PUG-View is intended to support the retrieval of unstructured, largely textual annotation data (e.g., excerpts about handling or first aid procedure for a chemical). The data models for the JSON/XML returned by these services are also completely different. In general, PUG-REST is intended to be used to grab small, specific bits of information; whereas PUG-View is used for larger reports, another reason that PUG-View does not handle multiple records in a single request.

* Some users are often confused with PUG-View and PUG-REST.  While PUG-REST retrieves property values computed by PubChem, PUG-View retrieves annotations collected from other data sources. 
* Contrary to PUG-REST, PUG-View takes only CID (rather than chemical names, InChIKeys or other identifiers). Therefore, to get annotations corresponding to non-CID identifiers, they need to be converted to CIDs first and then those CIDs should be used in PUG-View requests.
* Another important difference between PUG-REST and PUG-View is that PUG-View cannot take multiple CIDs in a single request, whereas PUG-REST can. That is, of the following two PUG-View requests, only the first one will work:
  * (Correct) https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/1/JSON?heading=Substances+by+Category
  * (Incorrect) https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/1,2,3/JSON?heading=Substances+by+Category