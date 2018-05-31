# Basic SPARQL
1. Go to the SPARQL interface of your RDF store at http://localhost:7200/sparql
2. Make sure you are connected to the data repository (top right)
3. Run this basic SPARQL query
`SELECT `
`?s ?p ?o `
`WHERE {`
`?s ?p ?o .`
`} `
`LIMIT 10`