* Transition feature and issue boards to Azure DevOps
* Connect Azure DevOps to Github code or move to Azure DevOps code repo
* Azure DevOps redesign of ci/cd process
   * Site to pull from both master branches
   * Create dev branch to work off of for API
* Authentication and Authorization
   * Connect to Sogeti Active Directory (I think Travis Lingenfelder showed a demo of this at Azure Show and Tell in April)
   * Add Permissions for different user levels
* Configure API for Azure ElasticSearch instance
* Data encryption
* SSL
* Expand Search feature to use ElasticSearch
* Images (requires Authentication)
* Expand Experience to have Projects and images
* Add a Colleges drop-down in Education for a curated list
   * Rewrite of edu/cert feature (if necessary)
* Refactor of Skills feature to be less confusing/bug prone
* Refactor of Snackbar success/fail messages
* Code base consistency/optimization pass
* Export to display skills by DisplayOrder (easy for new person to do)
* API JWT Bearer Authorization
* Change Experiences to Display how Kevin wants it
* Use ES as search only and use other source for storage integrating using the ELK stack (Elasticsearch, Logstash, Kibana)
* consolidate teams