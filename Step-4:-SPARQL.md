# Basic SPARQL
1. Go to the SPARQL interface of your RDF store at http://localhost:7200/sparql
2. Make sure you are connected to the data repository (top right)
3. For the moment switch of inference (klik on >> on the right hand side - include inferred data should be off)
4. Run this basic SPARQL query
`SELECT ?s ?p ?o WHERE { ?s ?p ?o . } LIMIT 10`

# SPARQL for patients
1. SPARQL for your patients given that
* patient class is ncit:C16960
* the prefix for ncit is  <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#> 
* the predicate for being a certain class is rdf:type (or short a)  

# SPARQL for sex
1. SPARQL for the sex uri of your patients given that
* the uri of the predicate has_biological_sex is roo:P100018
2. Add the sex type to the patient

# Get labels from the ROO
Code like ncit:C28421 do not mean much to humans. Here we are going to look up what they mean

 

