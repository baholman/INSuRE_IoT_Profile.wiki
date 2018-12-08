Before you can use this application, you need to pull in the correct dependencies and setup the required file structure. The below instructions will walk you through how to complete that process.

There may be some instructions that you can skip if you already have certain steps of this process done.

Please keep in mind that this code base requires that you use Python v3 and pip v3.

## How to set up the program:
1. Clone this repository to your local machine
2. Navigate into the repository directory
3. Run 'pip3 install scapy' to download the scapy library for python (https://scapy.readthedocs.io/en/latest/)
4. Run 'apt-get install libpcap-dev' to download the libpcap-dev library (http://www.tcpdump.org/)
5. Run 'pip3 install pcapy' to download the pcap library for python (https://pypi.org/project/pcapy/)
6. Run 'pip3 install -U scikit-learn' to download the scikit-learn library for python (https://scikit-learn.org/stable/documentation.html)
7. Run 'pip3 install matplotlib' to download the matplotlib library for python (https://matplotlib.org/contents.html)

## How to run the program:
1. Put all PCAP files in a specific directory
2. Make a JSON output directory
3. Run 'python3 DeviceDetector.py <pcap_input_directory> <json_output_directory>'

## Optional graph popup:
1. Run 'sudo apt-get install feh'
2. install X server app such as Xming (https://sourceforge.net/projects/xming/)
3. Add display graph flag equal to "True"


/experiments

../exp1/

../../pcaps/ <- Put all your pcap files in this folder

../../content_json/ <- The program will output all the JSON files that contain the packet contents in here

../../time_flow_json/ <- The program will output all the JSON files that contain the time flow information in here

../../training_json/ <- This directory is where you need to move the JSON files you want to use for training

../../eval_json/ <- This directory is where you need to move the JSON files you want to use for training

../../content_features.json <- This file specifies the features for the packet contents

../../time_flow_features.json <- This file specifies the features for the time flow analysis
