* Reset your osio account -> https://openshift.io/$USER/_cleanup
* Fork https://github.com/bucharest-gold/nodejs-health-check/ to your github user ($GH_USER)
* Modify your .openshiftio/application.yaml with this https://github.com/chmouel/nodejs-health-check/blob/master/.openshiftio/application.yaml (it adds the SUFFIX to names) and push to your repo
* Modify your Jenkinsfile like this https://github.com/chmouel/nodejs-health-check/blob/master/Jenkinsfile
* Start Pipeline
