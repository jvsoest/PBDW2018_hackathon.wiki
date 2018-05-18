After running the docker service infrastructure, users should be able to open the jupyter notebook on their own machine. This notebook server is running at [http://localhost:8888](http://localhost:8888). In the notebook server are several notebooks available to perform several steps regarding data importing. Below is a description of what every notebook does, and how to use it.

## Step 2.1: Importing data
Some data sources are still in excel/csv files, and need to be imported manually. The notebook called [import.ipynb](http://localhost:8888/notebooks/import.ipynb) shows an example how to read a csv file, and load it into the postgres database, available in the suite of docker services.

If you just want to load the sample dataset, you can just run the complete notebook in the toolbar above, by pressing the fast-forward button.

![](images/Jupyter1.png)

## Step 2.2: Load R2RML template
After loading in the data, we need to load a conversion "recipe" to convert data from relational databases into triples. This conversion recipe is coded into the W3C recommended Relational 2 RDF Mapping Language (shorthand R2RML).
This mapping language provides a syntax to describe the final data structure, and a method to provide SQL queries to retrieve data from relational databases.
To load the template, please open and run the loadR2RML notebook at [http://localhost:8888/notebooks/loadR2RML.ipynb](http://localhost:8888/notebooks/loadR2RML.ipynb).

In this notebook, the first cell gives a user input form to specify the RDF database (called SPARQL endpoint) URL, and the location of the mapping file. The second cell afterwards reads the mapping file, and saves the contents into the RDF database.

The current pre-filled values are applicable for the current example, and only need to be changed when loading a different R2RML file and/or using a different SPARQL endpoint.

## Step 2.3: Provide the correct SQL query
The SQL query provided in the R2RML template does not work on every database, and needs to be changed manually.
Please run the Validator notebook ([http://localhost:8888/notebooks/Validator.ipynb](http://localhost:8888/notebooks/Validator.ipynb)) to update the SQL query, to match the requirements. Please execute the cells step-by-step.

**Mind that saving the SQL query means that the R2RML conversion tool (which runs every minute) needs to execute, before results apply.**


## Step 2.4: Mapping local terminologies to standard maintained terminologies
Please run the termMapping notebook ([http://localhost:8888/notebooks/termMapping.ipynb](http://localhost:8888/notebooks/termMapping.ipynb)) as a whole to perform the actual terminology mapping.

After saving/removing mappings, the notebook needs to be re-run before changes are shown.

