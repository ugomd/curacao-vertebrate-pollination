------
### Curaçao vertebrate-flower interactions (preview)

### First release
16.12.2026

### Authors 
Ugo Mendes Diniz, Vidisha Bansal, Sara Diana Leonhardt (Technical University of Munich). Contact: Ugo Diniz (ugomdiniz@gmail.com). Reviewer: Jorrit Poelen	(jhpoelen@jhpoelen.nl)
		
### Description
DwC-compliant dataset preview of vertebrate-flower interactions in Curaçao, collected between March and May 2026 through direct observations of visitation from birds to plants in systematic transect walks. All interactions involve birds touching the reproductive parts of plants unless stated otherwise. Data were collected in the context of the Butterfly project (https://butterfly-europe.eu/), funded by EU Horizon (https://cordis.europa.eu/project/id/101181930). A random subset of 100 interactions of the full dataset is made available. 

### Indexing
[![GloBI Review by Elton](../../actions/workflows/review.yml/badge.svg)](../../actions/workflows/review.yml) [![DOI](https://zenodo.org/badge/26293374.svg)](https://zenodo.org/badge/latestdoi/26293374) [![GloBI](https://api.globalbioticinteractions.org/interaction.svg?accordingTo=globi:ugomd/curacao-vertebrate-pollination)](https://globalbioticinteractions.org/?accordingTo=globi:ugomd/curacao-vertebrate-pollination)

This publications is configured to be indexed by Global Biotic Interactions (GloBI, https://globalbioticinteractions.org). 

### License 
This dataset is licensed under a Creative Commons Attribution (CC-BY) 4.0 License.	

### Files

```
hash://md5/2a42c1ce6bb5c3839146c14e4e9756a8  eml.xml
hash://md5/20276dc9153390a9084ed39aae2c1da8  meta.xml
hash://md5/d3a4ec5557a40e9ff9feb49cf7ff31e5  occurrence.txt
```
### Schema 

Data columns in occurrence.txt

```		
Number			Sequential number for ordering occurrences.

eventNumber		Sequential number for ordering sampling events.

year			Year of record.

month			Month of record.

eventDate		Date of the sampling event (transect walk).

occurrenceID		Unique identifier of the occurrence, in the formate "CUR-date-eventNumber-Number".

country			Name of the country where the occurrence was registered.

locality		Name of the locality within the country where the event took place.

decimalLatitude		Latitude.

decimalLongitude	Longitude.

samplingProtocol	Protocol used to sample the interactions.

eventRemark		Remarks about the sampling event.

recordedBy		Name of the persons who recorded the occurrence.

basisOfRecord		The means used to record the occurrence.

identifiedBy		Name of the persons who identified the species involved in the occurrence.

recordedByID		ORCID identifiers of the recorders.

idenfitiedByID		ORCID identifiers of those responsible for identifying the species involved in the occurrence.

family			Name of the taxonomic family of the recorded bird species.

scientificName		Scientific name (when known) of the occurrence (bird).

associatedTaxa		Scientific name (when known) of the associated plant taxa of the occurrence (i.e., plant species whose flowers were visited).

observationRemark	Remarks about the recorded interaction.
```


