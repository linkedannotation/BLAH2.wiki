Mapping of the original entity types in the corpora to the [UMLS semantic types or groups](https://metamap.nlm.nih.gov/Docs/SemGroups_2013.txt).

Some of the corpora can be visualized at the [WBI corpora repository] (corpora.informatik.hu-berlin.de).

## AnEM

Link to [AnEM corpus](http://www.nactem.ac.uk/anatomy/)

* Cell: ANAT|Anatomy|T025|Cell
* Pathological_formation: ?
* Tissue: ANAT|Anatomy|T024|Tissue
* Organism_substance: ?
* Multi-tissue_structure: ?
* Organ: ANAT|Anatomy|T023|Body Part, Organ, or Organ Component
* Organism_subdivision: ?
* Anatomical_system: ?
* Cellular_component: ANAT|Anatomy|T026|Cell Component
* Developing_anatomical_structure: ?
* Immaterial_anatomical_entity: ?

## BioInfer

Link to [BioInfer corpus](http://mars.cs.utu.fi/BioInfer/)

* Gene/protein/RNA: ?
* Individual_protein: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* Gene: GENE|Genes & Molecular Sequences|T028|Gene or Genome
* Protein_family_or_group: ?
* Protein_complex: ?
* DNA_family_or_group: ?

## CellFinder

Link to [CellFinder corpus](https://www.informatik.hu-berlin.de/de/forschung/gebiete/wbi/resources/cellfinder)

* CellType: ANAT|Anatomy|T025|Cell
* Species: LIVB|Living Beings
* GeneProtein: GENE|Genes & Molecular Sequences|T028|Gene or Genome
* Anatomy: ANAT|Anatomy
* CellLine: ?
* CellComponent: ANAT|Anatomy|T026|Cell Component

Remarks:
1. Missing type for cell lines in UMLS, there is also no standard database/terminology for cell lines, but Cellosaurus (08/July/15) is a decent alternative.

## Drug-drug interaction (DDI) 

Link to [DDI corpus](http://labda.inf.uc3m.es/doku.php?id=en:labda_ddicorpus)

* group: CHEM|Chemicals & Drugs
* drug (generic name): CHEM|Chemicals & Drugs
* drug_n: CHEM|Chemicals & Drugs
* brand (active substances not approved for human use, e.g., toxins, pesticides): CHEM|Chemicals & Drugs

## GeneTag

Link to GeneTag corpus??

* GENE: GENE|Genes & Molecular Sequences|T028|Gene or Genome
* ALTGENE: GENE|Genes & Molecular Sequences|T028|Gene or Genome

Remarks:
1. OpenAnnotation: attribute for alternative name
2. PubMed: retrieve the PMIDs or does PubAnnotation automatically retrieve them?

## Genia corpus

Link to [Genia corpus](http://www.nactem.ac.uk/aNT/genia.html)

source, natural, organism:

* multi_cell: LIVB|Living Beings|T204|Eukaryote
* mono_cell: LIVB|Living Beings|T194|Archaeon
* virus: LIVB|Living Beings|T005|Virus

source, natural:

* body_part: ANAT|Anatomy|T023|Body Part, Organ, or Organ Component, ANAT|Anatomy|T017|Anatomical Structure, ANAT|Anatomy|T029|Body Location or Region, ANAT|Anatomy|T030|Body Space or Junction, ANAT|Anatomy|T031|Body Substance, ANAT|Anatomy|T022|Body System
* tissue: ANAT|Anatomy|T024|Tissue
* cell_type: ANAT|Anatomy|T025|Cell
* cell_component: ANAT|Anatomy|T026|Cell Component

source, artificial:

* cell_line: ANAT|Anatomy|T025|Cell
* other_artificial_source: ?

substance, compound, organic, amino_acid, protein:

* protein_family_or_group: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* protein_complex: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* protein_molecule: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* protein_subunit: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* protein_substructure: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* protein_domain_or_region: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* protein_N/A: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein

substance, compound, organic, amino_acid: 

* peptide: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein
* amino_acid_monomer: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein

substance, compound, organic, nucleic_acid, DNA: 

* DNA_domain_or_region
* DNA_molecule: ?
* DNA_family_or_group: ?
* DNA_substructure: ?
* DNA_N/A: ?

substance, compound, organic, nucleic_acid, RNA:

* RNA_domain_or_region
* RNA_molecule: ?
* RNA_family_or_group: ?
* RNA_substructure: ?
* RNA_N/A: ?

substance, compound, organic, nucleic_acid:

* nucleotide: CHEM|Chemicals & Drugs|T114|Nucleic Acid, Nucleoside, or Nucleotide
* polynucleotide: ?

substance, compound, organic:

* lipid: CHEM|Chemicals & Drugs|T119|Lipid
* carbohydrate: CHEM|Chemicals & Drugs|T118|Carbohydrate
* other_organic_compound: CHEM|Chemicals & Drugs|T109|Organic Chemical

substance, compound:

* inorganic: CHEM|Chemicals & Drugs|T197|Inorganic Chemical

substance:

* atom: CHEM|Chemicals & Drugs|T196|Element, Ion, or Isotope

root:

* other_name: ?

## IEPA

Link to IEPA corpus?

* Protein: CHEM|Chemicals & Drugs|T116|Amino Acid, Peptide, or Protein

## Linneaus

Link to [Linneaus corpus](http://linnaeus.sourceforge.net/)

* Species: LIVB|Living Beings

Remarks:
1. Check each annotation (NCBI) in UMLS and get the respective semantic type.

##Osiris

Link to [Osiris corpus](https://sites.google.com/site/laurafurlongweb/databases-and-tools/corpora)

* gene: GENE|Genes & Molecular Sequences|T028|Gene or Genome
* variant: GENE|Genes & Molecular Sequences|T028|Gene or Genome

##S800 

Link to [S800 corpus](http://species.jensenlab.org/)

* Protistology: ?
* Entomology: ?
* Virology: LIVB|Living Beings|T005|Virus
* Bacteriology: LIVB|Living Beings|T007|Bacterium
* Zoology: LIVB|Living Beings|T011|Amphibian, LIVB|Living Beings|T008|Animal, LIVB|Living Beings|T012|Bird, LIVB|Living Beings|T013|Fish, LIVB|Living Beings|T015|Mammal, LIVB|Living Beings|T014|Reptile, LIVB|Living Beings|T010|Vertebrate
* Mycology: LIVB|Living Beings|T004|Fungus
* Botany: LIVB|Living Beings|T002|Plant
* Medicine: ? LIVB|Living Beings|T016|Human, LIVB|Living Beings|T101|Patient or Disabled Group

Remarks:
1. Check each annotation (NCBI) in UMLS and get the respective semantic type.

## SNP Corpus

Link to [SNP corpus](http://www.scai.fraunhofer.de/en/business-research-areas/bioinformatics/research-development/information-extraction-semantic-text-analysis/named-entity-recognition/snp-normalization-corpus.html)

* NSM (nucleotide sequence mutations): GENE|Genes & Molecular Sequences|T028|Gene or Genome
* PSM (protein sequence mutations): GENE|Genes & Molecular Sequences|T028|Gene or Genome

## Variome

Link to [Variome](http://www.opennicta.com.au/home/health/variome)

* disease: DISO|Disorders|T047|Disease or Syndrome
* cohort-patient: ?
* body-part: ANAT|Anatomy|T023|Body Part, Organ, or Organ Component
* gene: GENE|Genes & Molecular Sequences|T028|Gene or Genome
* Disorder: ?
* mutation: ?
* Concepts_Ideas: ?
* Anatomy: ? ANAT|Anatomy|T017|Anatomical Structure
* size: ?
* Living_Beings: LIVB|Living Beings
* Physiology: ?
* age: ?
* Phenomena: PHEN|Phenomena
* ethnicity: ?
* Chemicals_Drugs: CHEM|Chemicals & Drugs
* gender: ?
* characteristic: 
* Procedures: PROC|Procedures
* Ph: ?