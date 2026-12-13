def sharedPipelinesVersion = 'main'
env.SHARED_JENKINS_PIPELINES_VERSION = sharedPipelinesVersion

library "shared-jenkins-pipelines@${sharedPipelinesVersion}"

platformioPipeline('offbeatCredentialsId': "offbeatCredentialsId"
,'arduinoFqbn':'esp8266:esp8266:generic'
,'publishOffbeat':'false')