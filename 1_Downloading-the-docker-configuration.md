1. [Download this git repository](https://github.com/jvsoest/PBDW2018_hackathon/archive/master.zip) and extract the contents of the zip file
2. Inspect the docker-compose.yml file, to see if everything is configured properly, especially in the r2rml configuration (e.g. database URLs, usernames, passwords)
3. Open a command line terminal, and navigate to the folder where the docker-compose file is located
4. Run in the command line the following command: ```docker-compose up```. This will start the suite of docker containers and services for data conversion (including radiomics calculations).