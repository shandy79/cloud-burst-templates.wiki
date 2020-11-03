In general, the pipeline is event-driven, using JSON documents stored in Cloudant and files stored in COS to maintain the state of processing and the information flowing through the pipeline.  Cloudant serves as the event source, emitting notifications to the Functions upon the creation or update of any JSON document.  Filters are used to route event notifications to the appropriate Functions.  The initial creation of a JSON document representing the pipeline execution and its corresponding input file triggers the execution of the first pipeline step, which is implemented as a Function in Python.  As that Function completes, new segments are created with each segement's JSON document written to Cloudant and data file written to COS.  The pipeline proceeds in this manner until complete.  The typical pipeline might consist of the five steps below, but steps 2-4 may also be repeated for more complex analyses.

## Order of Pipeline Steps

1. cloud_burst_input.py
   1. Description:  accepts a data file as input, uploads it to COS and creates the corresponding JSON document in Cloudant to document the pipeline status
   1. GitHub:  https://github.com/shandy79/cloud-burst-templates/blob/main/python_clients/cloud_burst_input.py
1. create_segments
   1. Description:  takes the input data file uploaded by the pipeline submission script and divides it into numerous segments.  Each segment is saved to COS and has an associated JSON document created in Cloudant.  Segment size is a parameter.  Segment files are saved as NumPy arrays in *.npy format.
   1. GitHub:  https://github.com/shandy79/cloud-burst-templates/tree/main/python_functions/create_segments
1. analyze_segment
   1. Description:  either a Python script or a custom Docker runtime containing analytical code.  Accepts a single data segment file and applies the analysis algorithm to it.  Saves a new *.npy file.
   1. GitHub:  https://github.com/shandy79/cloud-burst-templates/tree/main/python_functions/analyze_segment
1. reassemble_segments
   1. Description:  aggregates all analyzed segments for a pipeline run, reassembles them to a new output data file.  Updates the final JSON document for the pipeline run and cleans up most unnecessary files.
   1. GitHub:  https://github.com/shandy79/cloud-burst-templates/tree/main/python_functions/reassemble_segments
1. cloud_burst_output.py
   1. Description:  accepts a directory as input, then queries Cloudant for all completed pipeline runs and downloads their output data and *.json files
   1. GitHub:  https://github.com/shandy79/cloud-burst-templates/blob/main/python_clients/cloud_burst_output.py