Developed in a WSL Linux Ubuntu environment using [pipenv](https://pipenv.pypa.io/en/stable/).  Other virtual environment managers for Python, such as [virtualenv](https://virtualenv.pypa.io/en/latest/) or [conda](https://conda.io/en/latest/), are acceptable.  A [requirements.txt](https://github.com/shandy79/cloud-burst-templates/blob/main/requirements.txt) file that is suitable for building and running the [python_clients](https://github.com/shandy79/cloud-burst-templates/tree/main/python_clients) scripts is included in the Git repo.

Prerequisite:  a local copy of the Git repo - `git clone https://github.com/shandy79/cloud-burst-templates.git`, or consider creating a new repo from this template repo.  Once cloned, please review the code and documentation and add your own segmentation and analytical code to the designated files.

Discovering all of the steps required to set up, build, and run this project was a significant undertaking, so I've attempted to capture here what is required.

## Build Environment

1. Create your IBM Cloud user account in your organizational account space.  Access will be provisioned using the IAM dashboard in the web portal, with the required Access Policies applied.
   1. Access Policies
      1. All resource group
         1. resourceType string equals resource-group
         1. Role:  Viewer
      1. All service in all resource groups
         1. Roles:  Viewer, Operator, Editor, Reader, Writer, Manager
   1. Cloud Foundry
      1. Organization:  `<your_cloud_foundry_org>`
      1. Region:  US East/Washington DC
      1. Space:  dev-east
         1. Space roles:  Developer
1. Set up your IBM Cloud CLI installation, including the Functions plug-in.  You may wish to do this directly in Windows using PowerShell, or in WSL Ubuntu, or on another Linux installation if that is an option.  Commands required for set up can be found in the [bash_scripts/account_setup_cli.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/account_setup_cli.sh) script.  The use of WSL Ubuntu is recommended if you're developing on Windows.
   1. WSL Ubuntu:  https://ubuntu.com/wsl, https://docs.microsoft.com/en-us/windows/wsl/install-win10
   1. Visual Studio Code:  https://code.visualstudio.com/remote-tutorials/wsl/getting-started
1. Review the commands found in [bash_scripts/resource_setup.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/resource_setup.sh) for creation of the required Function namespaces and binding of the Cloudant Functions to the Cloudant package.  Only run these commands ONCE, as that will create the necessary resources.
1. If necessary, whether for the first time or in the case of updates to the `python_clients` scripts, run the script [bash_scripts/env_setup.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/env_setup.sh) to populate the `build` directory with dependency libraries, downloaded from Artifactory, and a directory structure suitable for building and deploying Functions to IBM Cloud.
   1. If the `build/lib directory` has not been created and populated, you will be prompted for your Artifactory user name and password and the dependencies will be downloaded.  This should only occur the first time this script is run.  Please contact [Steven Handy](mailto:steve.handy@gmail.com) for information regarding Artifactory, including account creation and the addition of dependencies not currently held in the repository.  Alternatively, this script can be modified to utilize local copies of the dependencies required for your pipeline.
   1. By default, the script will populate the build directory for your designated development environment.  This should be your usual mode of operation.  If you need to set up to deploy for production, delete all directories except for `lib`, then re-run `bash_scripts/env_setup.sh` with the argument `prod`.
1. The following only applies if your analysis step is being executed in a custom Docker runtime container.  Set up for the build of the Docker runtime container for the analysis step requires a local installation of the Docker Engine and the presence of the base container image (e.g., `ibmfunctions/action-python-v3.6`).  However, updating the container image defined in the [bash_scripts/functions_cli.sh](https://github.com/shandy79/cloud-burst-templates/blob/main/bash_scripts/functions_cli.sh) file (`--docker $IC_DOCKER`) requires an active `docker login` to [Docker Hub](https://hub.docker.com/).  If you wish to deploy, you will need to use your own Docker Hub account and update the Function definition command accordingly.
   1. Analysis Docker Runtime:  [analysis-docker_runtime](https://github.com/shandy79/cloud-burst-templates/tree/main/analysis-docker_runtime)
   1. Base Container Image:  `docker pull ibmfunctions/action-python-v3.6`
   1. Container Build:  `docker build -t $IC_DOCKER .`
   1. Container Push:  `docker push $IC_DOCKER`

## Development Process

1. Make changes to your code to implement the change requested by the issue
   1. Code to be edited resides primarily in the `python_functions` and `python_clients` directories and not in the `build` directory!
   1. Since all Function code is symbolically linked in the `build` directory from the `python_functions` directory, changes are automatically included when building and deploying Functions
   1. If changes are made to the two scripts in the `python_clients` directory, they must be copied afterwards to the `build/python_clients` directory.  Alternatively, it seems like running `bash_scripts/env_setup.sh` again will achieve the same effect.
1. Test your code changes
   1. If you've made changes to code in the `python_functions` directory, run `bash_scripts/functions_cli.sh` to push changes to the IBM Cloud.  By default, this script will update Functions in the development namespace.
   1. Submit test pipelines from the `build/python_clients` directory using the `cloud_burst_input.py` script.