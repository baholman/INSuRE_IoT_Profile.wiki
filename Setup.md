Before you can use this application, you need to pull in the correct dependencies and setup the required file structure. The below instructions will walk you through how to complete that process.

NOTE: There may be some instructions that you can skip if you already have certain steps of this process done. Additionally, we specified the version numbers for the packages we are using. If you have a similar version it may work fine for this program, but to assure compatibility, make sure to download the same version.

## How to set up the program:
1. Install Python v3.6.6
2. Install pip v9.0.1 (for Python 3.6)
3. Clone this repository to your local machine
4. Navigate into the repository directory
5. Run 'pip3 install -Iv scapy==2.4.0' to download the scapy library for python (https://scapy.readthedocs.io/en/latest/)
6. Run 'apt-get install libpcap-dev' to download the version 1.8.1 of the libpcap-dev library (http://www.tcpdump.org/)
7. Run 'pip3 install -Iv pcapy==0.11.4' to download the pcap library for python (https://pypi.org/project/pcapy/)
8. Run 'pip3 install -Iv -U scikit-learn==0.20.1' to download the scikit-learn library for python (https://scikit-learn.org/stable/documentation.html)
9. Run 'pip3 install -Iv matplotlib==3.0.2' to download the matplotlib library for python (https://matplotlib.org/contents.html)

## Optional Dependencies
There is an option where you can have the graphs created from this program pop up on your screen when the graphs are created. If you want the graphs to pop up on your screen, you need to download the below additional dependencies.

1. Run 'sudo apt-get install feh' to download version 2.32.2 of the feh library (https://feh.finalrewind.org/)
2. Install X server app such as Xming v 6.9.0.31 (https://sourceforge.net/projects/xming/)
3. Add display graph flag equal to "True"

## File Set Up
The program uses a specific file structure to process data. You will need to use the file structure specified if you want your data to be processed by this program. An example of this folder structure is available in the example_experiments directory in the repository directory. The below instructions will guide you through how to replace the dummy files with your files.

1. Locate the example_experiments directory in the repository directory
2. Copy the "example_experiments" directory and rename it to "experiments"
3. Navigate inside the experiments directory that you just created
4. Change the name of the directory called "exp1" to a name that you would like to use for your experiment (the name doesn't matter for the application)
5. Navigate inside the experiment directory
6. Navigate inside the "pcaps" directory
7. Delete all the dummy pcap files in this directory
8. Put the pcap files that you want to process in this directory
9. Navigate up one directory to the experiment directory
10. Create an CSV file in the experiment directory that you created that is called "device_labels.csv"
11. In the CSV file, create one column called "IP" and one column called "Label"
12. Add in the IP of every device on your network in the "IP" column and put the associated label in the "Label" column

NOTE: If you have multiple sets of pcap files that you want to process, you can make as many separate experiment directories in the "experiments" directory as you want. This folder structure was selected so you can process multiple experiments at the same time.