# Basic SPARQL
1. Go to the SPARQL interface of your RDF store at http://localhost:7200/sparql
2. Make sure you are connected to the data repository (top right)
3. For the moment switch of inference (click on >> on the right hand side - include inferred data should be off)
4. Run this basic SPARQL query
`SELECT ?s ?p ?o WHERE { ?s ?p ?o . } LIMIT 10`

## SPARQL for patients
1. SPARQL for your patients given that
* patient class is ncit:C16960
* the prefix for ncit is  <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#> 
* the predicate for being a certain class is rdf:type (or short a)  
![](images/SPARQL_Patients.PNG)

## SPARQL for sex
1. SPARQL for the sex uri of your patients given that
* the uri of the predicate has_biological_sex is roo:P100018
* the prefix for roo is  <http://www.cancerdata.org/roo/> 
2. Add the sex type to the patient
![](images/SPARQL_Patient_Sex_Type.PNG)

## Switch on inference 
1. Switch on inference (click on >> on the right hand side - include inferred data should be on)
2. Rerun the previous query including the following FILTER statement (this remove some inferred triples which are uninteresting)
`FILTER(!ISBLANK(?sextype)&&?sextype!=owl:Thing).`
![](images/SPARQL_Patient_Sex_Type_Inferred.PNG)

## Get labels from the ROO
Codes like ncit:C28421 do not mean much to humans. Here we are going to look up what they mean.
1. The terminology (ROO) is available at the following endpoint <http://localhost:7200/repositories/roo>
2. Lookup the label of sextype with rdfs:label in the ROO
`SERVICE <..> {..}`
![](images/SPARQL_Patient_Sex_Type_Inferred_Label.PNG)

## Remove superclass
1. Extend the FILTER statement above and remove the superclass Sex
![](images/SPARQL_Patient_Sex_Type_Inferred_Label_SuperclassRemoved.PNG)

 
# SPARQL to combine Radiomics and Clinical Data
Check out query.sparql (in the downloaded folder)
