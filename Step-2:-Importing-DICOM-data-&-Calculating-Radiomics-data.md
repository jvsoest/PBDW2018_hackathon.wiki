1. Go to the data desk and grab your USB stick
2. Copy the contents of the USB DICOM folder to ~\PBDW2018_hackathon-master\dicom
3. Run in the command line the following command: ```docker ps -a```, this give a list of containers which have started
4. Copy the name of the O-Raw container (e.g. pbdw2018_hackathon-master_oraw_1)
5. Run in the command line the following command: ```docker start pbdw2018_hackathon-master_oraw_1``` (or whatever the name of the container in step 4 is)
6. Run in the command line the following command: ```docker stats```