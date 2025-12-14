


Welcome to the digital_marketing wiki!


here i am push the image from docker local hist to ACR using jenkins pipeline

we have to create ACR->Azure container registry

<img width="1470" height="563" alt="image" src="https://github.com/user-attachments/assets/a8a518a3-9878-4313-af66-2e7b44a684c5" />


use below code to build the image from using git repo and create container for deploying the web page or app

https://github.com/ashok898/digital_marketing.git

<img width="1460" height="842" alt="image" src="https://github.com/user-attachments/assets/eb9a8cde-d12d-44a6-9a9b-412397102858" />


<img width="1565" height="822" alt="image" src="https://github.com/user-attachments/assets/51559e71-d863-4c73-99b1-44d9f0a293e8" />


<img width="1356" height="717" alt="image" src="https://github.com/user-attachments/assets/b27e03cd-8513-44bd-9c77-3fd2e79cb993" />




<img width="1314" height="507" alt="image" src="https://github.com/user-attachments/assets/640b6f81-1f6c-4c17-971b-2956ec47f916" />
<img width="1670" height="787" alt="image" src="https://github.com/user-attachments/assets/bbd8c2a0-b5ed-4eda-a16e-93f2ef465764" />



<img width="1681" height="568" alt="image" src="https://github.com/user-attachments/assets/22d0f2e0-0518-4d53-b94e-8fb96578dee4" />


<img width="1874" height="856" alt="image" src="https://github.com/user-attachments/assets/16e6f768-8e4e-40ea-9bc9-5911ccb713ac" />



pipeline{

    agent any

    stages{

        stage('code'){

            steps{

                git branch: 'flm', url: 'https://github.com/ashok898/digital_marketing.git'

            }

        }

        stage('build'){

            steps{

                sh 'docker build -t $acrloginservername/$repo:$tag 2128_tween_agency'

            }

        }

        stage('push'){

            steps{

                script {

                   // This step should not normally be used in your script. Consult the inline help for details.

                    withDockerRegistry(credentialsId: 'acr-credentials', url: 'https://mydockerregistary.azurecr.io') {

                        sh 'docker push $acrloginservername/$repo:$tag '

                   // some block

                          }

                }

            }

        }

            stage('deploy'){

                steps{

                sh 'docker run -itd --name $contname -p $contport:80 $acrloginservername/$repo:$tag'

                }

            }

    }

    
}
<img width="1701" height="793" alt="image" src="https://github.com/user-attachments/assets/5a9ed3e2-d715-44b0-84e4-9f183e29c3d4" />


<img width="1093" height="429" alt="image" src="https://github.com/user-attachments/assets/e644cab6-aca8-4e7b-b1fc-764feb53e78f" />

<img width="1525" height="718" alt="image" src="https://github.com/user-attachments/assets/b9f49e7e-4bc0-4913-9cfe-ef3fc8895546" />

<img width="1443" height="723" alt="image" src="https://github.com/user-attachments/assets/3cd07a3f-8460-430e-8606-adb66d22aca4" />
