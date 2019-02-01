The Rothamsted yield books contain extensive data on farm operations and past experiments. This project is using text mining methods to extract these data into useable digital formats for research. 

Although printed documents, the format of the yield books is sufficiently structured to allow extraction and manipulation of the data

Curation steps are as follows:
1. Scan document images
2. Extract and transform data using Tesseract and custom python scripts. Several different scripts are needed to cope with changes to the printed document formats. Merge extracted data into a draft CSV file 
3. Dataset tidying using OpenRefine - this mostly involves identifying clusters of similar turns and correcting gross errors
4. Detailed checking - this is the time consuming part and involves manually checking a sample of extracted records against the source yieldbooks - *Note that not every record is checked, errors may persist and some records may be missed from extraction*
5. Classification. This involves annotating the dataset using the Rothamsted pesticide list and Agronomy Ontology (not all required terms exist yet).
6. Final structuring. This involves 
    * separating grouped records into unique records
    * separating application rates and units
7. Publication 
 
