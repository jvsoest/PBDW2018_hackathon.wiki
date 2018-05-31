To become a Personal Health Train (PHT) Data Station, users need to install an application which registers and listens for incoming application execution requests.
This application runs Docker containers in a sandboxed environment, and therefore does not have access to the full operating system. These docker containers only know the direction FAIR RDF endpoint which we have setup in the previous steps.

## Prerequisites
To run the PHT client application, we need Python (v2.7 or 3.x), including the requests package. If these are not available, please use the following instructions:

**On windows:**
1. Download Python from [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. Install python by following the installation wizard
3. Open a command line window
4. Run the following command ```pip install requests``` to install needed dependencies

**On MacOS / Linux:**
Python is already pre-installed on MacOS, please continue with step 2 below.
1. Open a terminal window and run the command ```sudo apt-get update && apt-get install -y python curl```
2. Run the following set of commands:
```
curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py
sudo python get-pip.py
sudo pip install requests
```

## Install and configure data station
To install the PHT data station, please execute the following instructions:
1. Download the latest version of the data station software [here](https://github.com/PersonalHealthTrain/PyTaskManager/archive/master.zip)
2. Extract the downloaded zip file
3. Go to the "client" folder, and edit the file `config.json`
  a. Change the fields "name", "institute", "country", "email" according to your own description/preferences.
4. Open a command line window into ```<base_folder>/client```
5. Run the client using ```python runScript.py```