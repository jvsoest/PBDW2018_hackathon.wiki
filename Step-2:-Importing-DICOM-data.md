1. Go to the data desk and grab your USB stick
2. Copy the contents of the USB DICOM folder to ~\PBDW2018_hackathon-master\dicom
3. In a command prompt, run docker ps -a , this give a list of containers which have started
4. Copy the name of the O-Raw container (e.g. pbdw2018_hackathon-master_oraw_1)
5. In a command prompt, run docker start pbdw2018_hackathon-master_oraw_1 (or whatever the name of the container in step 4 is)