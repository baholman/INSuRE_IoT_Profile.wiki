_This is for people running this the first time. If you are running this after your first time, some steps may be ignored_

## How to run the program:
Put all PCAP files in a specific directory
Make a JSON output directory
Run 'python3 DeviceDetector.py <pcap_input_directory> <json_output_directory>'

## File Set Up
* Copy the "example_experiments" file into path called "experiments"
* Keep the same structure as the example_experiments folder
* Separate pcap or json files into training and eval data sets (typically, 80% training and 20% eval)
* Keep the json folders only if you have json files for the program
* Delete the json folders before running, if pcap files are not yet parsed.

## Running DeviceDetector
### Collecting packet data
* Run "python3 DeviceDetectory.py <experiment dir>"
* This ensures you have the appropriate json files
* The program will then prompt for input

### Moving files for processing
* Move all the JSON files you want to use to the training_json and eval_json files
* Modify the features of time flow analysis or the contents feature file

### Running KNN
* For KNN to run properly, add an attribute in the json file called "label".
* Put this attribute below "identifiers", and above "packets".
* Set this attribute equal to the device type (camera, amazon echo, etc.)
* Go back to the program and press 'Enter' to continue running KNN
* To install scikit-learn type in "pip3 install -U scikit-learn"

### Finding K-Value
* Uncomment function call to allow findKValue() to run
* Type "pip3 install matplotlib"
* Then, type "sudo apt-get install feh"
* install X server app such as Xming (https://sourceforge.net/projects/xming/)
* Rerun the program
* Change n_neighbors_count in trainAndPredict() to best fit graph
