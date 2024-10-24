Welcome to the Spikelets wiki!

Installation Guide 

* Install Anaconda, which includes Python and Jupyter Notebook: follow this installation guide: https://docs.anaconda.com/anaconda/install/windows/
* download code from Github
* install necessary Python packages: 
  * open Jupyter Notebook and navigate to folder that contains your code
![grafik](https://github.com/user-attachments/assets/e57542c0-cb80-4ff5-a664-1a43642d8f3a)

  * open new notebook
![Anleitung1](https://github.com/user-attachments/assets/7c02690f-625f-4008-9154-bcbd47cce0aa)
![Anleitung2](https://github.com/user-attachments/assets/63c07e08-fba1-47bd-80f9-bc71e35fac39)
  * a new window opens
![Anleitung3](https://github.com/user-attachments/assets/60c448de-95e6-4ddb-a376-6380d6c38e16)
  * type: !pip install -r requirements.txt
![Anleitung4](https://github.com/user-attachments/assets/550c7a4a-f008-434d-9905-10a1b61b1146)
  * it will take a moment for the packages to install, you can close the page afterwards

Run the Program
* open Jupyter Notebook and navigate to folder that contains your code, see above
* open new notebook, see above
* type the following in the command line. You need to adjust the path and the filename of the file you want to analyze as well as the plot title
* import Spikelets 
Spikelets.analyseSingleFiles("PATH/Filename.txt", "Plot Title")
![Anleitung5](https://github.com/user-attachments/assets/028fdaba-2a71-4636-bed0-d623cc69e1af)
* The program will automatically create the different plots and save them

