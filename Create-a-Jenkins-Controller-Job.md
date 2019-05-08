To help manage the lifecycle of the microservices application, we can create a Jenkins pipeline to manage the following lifecycle:

* start
* stop
* restart

1. Open the "Applications" folder
2. Click "New Item" and select Pipeline
3. Enter the item name as "manage_iot_microservices"
* Click the "Advance" button to enter the display name to "Manage IoT Microservices"
* Check "This project is parameterized" to add these parameters:
  * ENV (Active Choices Parameters)
  * NODES (String Parameter)
  * ACTION (Choice Parameter)

### ENV
**Script**
```
import jenkins.model.*

def envVars = Jenkins.instance.getGlobalNodeProperties()[0].getEnvVars()

return envVars['VALID_ENV'].tokenize(',')
```

**Fallback Script**
```
return ['local']
```

### NODES
**Description**
```
If given, deploy to given nodes (i.e., dev01, dev02)
```

### ACTION
**Choices**
```
start
stop
restart
```

### Pipeline
**Defintion**: Pipeline script
**Script**
```
pipeline {
    agent {
        node {
            label 'master'
            customWorkspace "workspace/${env.JOB_NAME}"
        }
    }
    environment {
        TARGET_ENV = "dev"
        ANSIBLE_HOST_KEY_CHECKING = "False"
        ANSIBLE_LIMIT = ""
    }
    stages {
        stage('Preparation') {
            steps {
                echo 'Checkout the deployer'
                
                git branch: 'master',
                    credentialsId: "git",
                    url: "https://github.com/openecs/deployer"                    
            }
        }
        stage('Deployment') {
            steps {
                echo 'Deployment'
                script {
                    if ( params.ENV == 'prod') {
                        env.SSH_KEY = 'ansible_prod'
                    }
                }                
                
                ansiblePlaybook credentialsId: "ansible", 
                	inventory: "${WORKSPACE}/playbooks/inventories/${params.ENV}/hosts", 
                	playbook: "${WORKSPACE}/playbooks/iotms-controller.yml",
                	extras: "-t ${params.ACTION}"
                    	
            }
        }
        stage('Validation') {
            steps {
                echo 'Run smoke testing'
            }
        }
    }

    post {
        always {
            echo "Send notification"
            wrap([$class: 'BuildUser']) {
                // requires user build vars plugin installed
                /*
                mail to: "${BUILD_USER_EMAIL}",
                    from: 'notification@naehas.com', 
                    replyTo: 'no-reply@naehas.com', 
                    subject: "Jenkins job ${JOB_BASE_NAME} (${BUILD_NUMBER}) execution status - $currentBuild.currentResult",
                    body: "Please go to ${BUILD_URL} and verify the build.\n\nNODE: ${NODE_NAME}\nDURATION: ${currentBuild.duration}ms"
                */
            }
                    
        }
        changed {
            echo "changed"
        }
        fixed {
            echo "fixed"
        }
        regression {
            echo "regression"
        }
        aborted {
            echo "aborted"
        }        
        success {
            echo "success"
        }
        failure {
            echo "failure"
        }
        unstable {
            echo "unstable"
        }
        unsuccessful {
            echo "unsuccessful"
        }
        cleanup {
            echo "cleanup"
        }        
    }
}
```
**Use Groovy Sandbox**: check

3. Click the "Save" or "Apply" button to save the change

To test the deployment, click the "Manage IoT Microservices" job. Then click "Build with Parameters" link on the left control panel.
