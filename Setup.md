# How to set up the program:
1. Clone this repo
2. Navigate into repo directory
3. Run 'pip3 install scapy'
4. Run 'sudo apt-get install libpcap-dev'
5. Run 'pip3 install pcapy'
6. Run 'pip3 install -U scikit-learn'
7. Run 'pip3 install matplotlib'

# How to run the program:
1. Put all PCAP files in a specific directory
2. Make a JSON output directory
3. Run 'python3 DeviceDetector.py <pcap_input_directory> <json_output_directory>'

# Optional graph popup:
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
