[IBM Cloud](https://www.ibm.com/cloud) provides capabilities similar to those of more prominent public cloud providers like [Microsoft Azure](https://azure.microsoft.com/en-ca/overview/) and [Amazon Web Services](https://aws.amazon.com/).  What follows is a listing of IBM Cloud serverless and transient compute resources utilized by this project, with links to relevant documentation.  The primary advantage of these features are that they are massively scalable at low cost and are readily available to researchers.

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
* Transient Virtual Servers:  https://cloud.ibm.com/docs/virtual-servers?topic=virtual-servers-about-vs-transient
  * Configuring notifications for reclaims of transient virtual servers:  https://cloud.ibm.com/docs/virtual-servers?topic=virtual-servers-configuring-notifications-for-reclaims-of-transient-virtual-servers#configuring-notifications-for-reclaims-of-transient-virtual-servers
  * Provisioning transient instances:  https://cloud.ibm.com/docs/virtual-servers?topic=virtual-servers-ordering-vs-transient#ordering-vs-transient
  * SoftLayer API:  https://sldn.softlayer.com/reference/softlayerapi/
    * SLDN Python Examples:  https://sldn.softlayer.com/python/
    * SoftLayer API Python Client:  https://github.com/softlayer/softlayer-python
* Code Engine:  https://cloud.ibm.com/docs/codeengine
  * Kubernetes:  https://kubernetes.io/docs/home/
  * Knative:  https://knative.dev/docs/