# Digital Crime Scene Investigation



## Overview

The objective of this project was to analyse a forensic disk image and uncover evidence related to **illegal wildlife trading**, specifically involving owls. 



The investigation follows industry-standard forensic procedures including **data acquisition, preservation, analysis, and reporting**, ensuring evidential integrity and legal admissibility.



---



## Case Study

The case involves: 

- Illegal trading of owls (protected species)

- A suspect system containing potential digital evidence

- A requirement to analyse forensic images using professional tools



---



## Objectives

- Perform forensic analysis on a disk image

- Identify and extract relevant digital artefacts

- Analyse user activity and intent

- Maintain integrity using hashing techniques

- Present findings in a structured forensic report



---



## Tools & Technologies Used

- **FTK Imager** – Disk imaging with hash verification 

- **Autopsy (Sleuth Kit)** – Forensic analysis and artefact extraction

- **fdisk, hdparm, smartctl** – Disk inspection

- **sha256sum** – Hash verification

- **Write Blockers** – Evidence integrity preservation



---



## Methodology



### 1. Evidence Acquisition

- Bit-by-bit disk imaging using `FTK Imager`

- Simultaneous generation of MD5 and SHA-256 hashes

- Verification of forensic image integrity



### 2. Analysis Process

- Image loaded into Autopsy

- Automated ingestion modules used:

  - Keyword search

  - File type analysis

  - Deleted file recovery

  - User activity tracking



### 3. Artefact Extraction

Key artefacts identified include:

- User directories and OS information

- Image files of owl species

- PDF documents related to owl care

- Downloaded research files and bibliography



---



## Key Findings



The forensic investigation revealed:



- The suspect (**Sarah McAvoy**) showed a **clear pattern of research and intent** related to owl ownership :contentReference[oaicite:1]{index=1}  

- Multiple owl images were stored in structured folders such as:

  - `Desktop/pets`

  - `Documents/New Pet Care`

- Documents such as:

  - `Owl_Keeping.pdf`

  - `Owl_Emergency_Care.pdf`

  indicate **preparation for illegal pet ownership**

- Timeline analysis shows:

  - **Jan 27, 2017** → Initial research (images)

  - **Feb 1, 2017** → Advanced preparation (care documents)



---



## Evidence Highlights



- Snowy Owl images and species-specific research

- Care guides indicating long-term ownership planning

- Organised folder structure suggesting deliberate intent

- Deleted files indicating attempt to conceal evidence



---



## Forensic Conclusion



The analysis demonstrates a **progressive and intentional effort** to illegally acquire and keep owls as pets.  



The suspect's actions include:

- Systematic research

- Preparation for ownership

- Organisation of evidence

- Attempted deletion of incriminating files



This strongly supports the conclusion of **premeditated illegal activity**.



---



## Learning Outcomes

- Practical application of digital forensic tools

- Understanding forensic investigation lifecycle

- Evidence handling and integrity verification

- Analytical reasoning in cybercrime cases



---



## How to Use This Repository



1. Clone the repository:

   ```bash

   https://github.com/Admin2099/Wildlife-Trafficking-Investigation.git