_This is for people running this the first time. If you are running this after your first time, some steps may be ignored_

## How to run the program:
* Put all PCAP files in a specific directory
* Delete any JSON output directory
* Run CollectFlows in order to parse PCAP files into json flows
* Run Classify to run the machine learning algorithm to classify a device based on the flows

## File Set Up
* Copy the "example_experiments" file into path called "experiments"
* Keep the same structure as the example_experiments folder
* Separate pcap or json files into training and eval data sets (typically, 80% training and 20% eval)
* Keep the json folders only if you have json files for the program
* Delete the json folders before running, if pcap files are not yet parsed.

## Running CollectFlows
### Collecting packet data
* Run "python3 CollectFlows.py <experiment directory> <verbose>"
* This separates PCAP files into flows stored in json files

### Moving files for processing
* Move the device directory you want to use to the training_json and eval_json files
* Ensure you have CSV file in your experiment directory

## Running Classify
### Running KNN
* Run "python3 Classify.py <experiment directory> <display graph>"
* This will out put the accuracy to a file called "scores.json" in the experiments directory
* This will out put a report of the True Positive, False Negative, True Negative, and False Positive Rates of each device in a new directory called "device_report" 

### Finding K-Value
* Uncomment function call to allow findKValue() to run
* Run "python3 Classify.py <experiment directory> <display graph>"
* Decide if you want the output to display the graph (display graph = True) or just add a file to the experiment directory (display graph = False)
* Change n_neighbors_count in trainAndPredict() to best fit graph
