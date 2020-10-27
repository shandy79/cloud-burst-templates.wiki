# IBM Cloud Overview

[IBM Cloud](https://www.ibm.com/cloud) provides capabilities similar to those of more prominent public cloud providers like [Microsoft Azure](https://azure.microsoft.com/en-ca/overview/) and [Amazon Web Services](https://aws.amazon.com/).  These templates are derived from a collaboration between the [Queen's University](https://www.queensu.ca/) [Centre for Advanced Computing](https://cac.queensu.ca/) and [IBM Canada](https://www.ibm.com/ca-en) that produced proof of concept pipelines to demonstrate that certain classes of traditional HPC workloads could be adapted to run in public clouds using a combination of serverless and transient compute resources.  The primary advantage of these features are that they are massively scalable at low cost and are readily available to researchers.

What follows is a listing of IBM Cloud features utilized by this project, with links to relevant documentation.

## IBM Cloud Features

* Web Portal:  https://cloud.ibm.com/
* CLI:  https://cloud.ibm.com/docs/cli?topic=cloud-cli-getting-started
* Functions:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-getting-started
  * Serverless platform based on Apache OpenWhisk:  https://openwhisk.apache.org/documentation.html
  * CLI Plug-in:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-cli_install#cli_plugin_setup
  * Runtimes:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-runtimes
    * Python Runtimes:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-runtimes#openwhisk_ref_python_environments
    * Docker Runtime:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-prep#prep_docker
  * Packaging large Python dependencies in a custom Docker image:  https://cloud.ibm.com/docs/openwhisk?topic=openwhisk-prep#prep_python_docker
  * Serverless Computing using IBM Cloud Functions:  https://www.youtube.com/watch?v=G3bqRndQtQg
* Cloudant:  https://cloud.ibm.com/docs/services/Cloudant?topic=cloudant-getting-started-with-cloudant
  * NoSQL database based on CouchDB:  https://docs.couchdb.org/en/stable/
  * Python Library: https://python-cloudant.readthedocs.io/en/stable/
  * Functions Integration:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-pkg_cloudant
  * Filters
    * https://cloud.ibm.com/docs/services/Cloudant?topic=cloudant-design-documents#filter-functions
    * https://docs.couchdb.org/en/master/ddocs/ddocs.htm
  * Views
    * https://cloud.ibm.com/docs/services/Cloudant?topic=cloudant-views-mapreduce
    * https://docs.couchdb.org/en/master/ddocs/views/nosql.html
    * https://python-cloudant.readthedocs.io/en/stable/view.html
  * Avoiding Document Conflicts
    * https://developer.ibm.com/dwblog/2015/cloudant-document-conflicts-three/
* Cloud Object Storage (COS):  https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-getting-started
  * Python Library:  https://ibm.github.io/ibm-cos-sdk-python/
    * https://cloud.ibm.com/docs/services/cloud-object-storage/libraries?topic=cloud-object-storage-python
  * Functions Integration:  https://cloud.ibm.com/docs/openwhisk?topic=cloud-functions-pkg_obstorage
  * Aspera Connect:  https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-aspera&programming_language=python
    * Python Library:  https://cloud.ibm.com/docs/cloud-object-storage/libraries?topic=cloud-object-storage-python#python-examples-aspera
