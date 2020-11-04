Given that the contents of this repository represent a template, it is expected that one must add code to implement your project.  This page will catalogue the places in the various files required to create a complete pipeline.  The files are presented in a general order of execution, but please note that virtually all files in this list must be updated, with the exceptions noted.

1. [bash_scripts/resource_setup.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/resource_setup.sh)
   1. `IC_CLOUD_FOUNDRY_ORG='<your_cloud_foundry_org>'`
   1. Update `<your_org>` to match the organization name used when the Function Namespace and Cloudant resources were created in IBM Cloud
1. [bash_scripts/env_setup.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/env_setup.sh)
   1. `LIB_ARY=( 'cos_aspera.tar.gz' ...` - Update to include the list of all dependency `*.tar.gz` files required across your Functions
   1. `FN_FILES=( "${SRC_FN_DIR}/create_segments.py" ...` - For each `FN_FILES` array definition, update the listed dependencies to match those of your project for the corresponding step
   1. `touch ${BUILD_DIR}/${FN_NAME}/<your_input_data_file>` - Either remove or update this and the nearby line to make any desired test input files available in your `build` directory
1. [bash_scripts/functions_cli.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/functions_cli.sh)
   1. `IC_CLOUD_FOUNDRY_ORG='<your_cloud_foundry_org>'`
   1. Update `<your_org>` to match the organization name used when the Function Namespace and Cloudant resources were created in IBM Cloud
   1. Or if you are using a custom Docker runtime, update `IC_DOCKER='<docker_hub_user>/<docker_img>:<docker_img_tag>'` and uncomment the related line in Step 2
1. [ibm_creds.py](https://github.com/shandy79/cloud-burst-templates/blob/main/ibm_creds.py)
   1. `CLOUDANT_DATABASE = '<cloudant_db_instance_name>'`
   1. `COS_BUCKET = '<cos_bucket_instance_name>'`
   1. Anywhere a series of X's is found in a string, e.g., `CLOUDANT_USERNAME = 'XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX-bluemix'`
1. [ibm_fn_helper.py](https://github.com/shandy79/cloud-burst-templates/blob/main/ibm_fn_helper.py)
   1. `OUTPUT_FILE_EXT = 'extension'` - Replace `extension` with the extension of the output file, e.g., tsv, h5, vcf
   1. `SEGMENT_TYPE = 'analysis_type'` - Replace `analysis_type` with a name describing the analysis to take place, e.g., preprocessing, classification, etc.
   1.  `DEFAULT_SEGMENT_SIZE = 864000` - Replace 864000 with a reasonable default size for the segments created in the `create_segments` Function
1. [python_functions/cloudant_filters.json](https://github.com/shandy79/cloud-burst-templates/blob/main/python_functions/cloudant_filters.json)
   1. Update `<segment_type>` to match the value set for `SEGMENT_TYPE` in `ibm_fn_helper.py`
   1. Add this file to your Cloudant database.  It should appear as a Design Document.
1. [python_functions/cloudant_views.json](https://github.com/shandy79/cloud-burst-templates/blob/main/python_functions/cloudant_views.json)
   1. Update `<segment_type>` to match the value set for `SEGMENT_TYPE` in `ibm_fn_helper.py`
   1. Add this file to your Cloudant database.  It should appear as a Design Document.
1. [python_clients/cloud_burst_input.py](https://github.com/shandy79/cloud-burst-templates/blob/main/python_clients/cloud_burst_input.py)
   1. `_INPUT_FILE_EXT = r'\.h(df?)?5$'` - Update this regex to match the extension of your input file
   1. `_INPUT_FILE_DESC = 'a directory containing HDF5 files or one or more HDF5 files to be processed'`
1. [python_functions/create_segments/create_segments.py](https://github.com/shandy79/cloud-burst-templates/blob/main/python_functions/create_segments/create_segments.py)
   1. `#### TODO: Open and read data from raw input file.  Determine data size.` - Add code to perform those operations, making sure your data has been assigned to `local_file_data` and the total length/size of the data is assigned to `local_file_size`.
   1. `#### TODO: Populate segment_data_ary data from local_file_data here!` - Self-explanatory.  Please note that this template assumes that your data is being handled in NumPy arrays.  If you don't want to or can't handle your data this way, additional changes will be required.
   1. `#### TODO: Close the input file if necessary!` - Just a reminder in case this is required
1. [python_functions/analyze_segment/analyze_segment.py](https://github.com/shandy79/cloud-burst-templates/blob/develop/python_functions/analyze_segment/analyze_segment.py)
   1. `#### TODO: Define analysis algorithms here.  Return type is assumed to be a NumPy array.`
1. [python_functions/reassemble_segments/reassemble_segments.py](https://github.com/shandy79/cloud-burst-templates/blob/develop/python_functions/reassemble_segments/reassemble_segments.py)
   1. `#### TODO: Refine this general pattern to suit your specific case` - Your output data type may require handling more complex than a simple "open-write-close" idiom, or your segments may not have been saved as NumPy arrays.  Tailor the code in this file to match.
   1. `#### TODO: Output analyzed_segment_data here` - Even if most of your reassembly matches the template, this line in particular should be reviewed
