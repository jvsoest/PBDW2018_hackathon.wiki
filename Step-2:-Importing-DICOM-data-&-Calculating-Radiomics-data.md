1. Go to the data desk and grab your USB stick
2. Copy the contents of the USB DICOM folder to <your_local_folder_path>\PBDW2018_hackathon-master\dicom
3. Run in the command line the following command: ```docker ps -a```, this give a list of containers which have started
4. Copy the name of the O-Raw container (e.g. pbdw2018_hackathon-master_oraw_1)
5. Run in the command line the following command: ```docker start pbdw2018_hackathon-master_oraw_1``` (or whatever the name of the container in step 4 is)
6. Run in the command line the following command: ```docker stats```

Step 5 will initiate the execution of the radiomics pipeline, where step 6 will show you a task-manager indicating that o-raw is consuming CPU time and memory.

Finally, you can check the output of o-raw in the RDF store, running at [http://localhost:7200/](http://localhost:7200).
Select the database "data", and in the left menu, select explore -> Class hierarchy. This will show the concepts available as URLs.