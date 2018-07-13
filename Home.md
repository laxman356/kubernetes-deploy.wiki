**Lets start deploying pods using Kubernetes**

Before we start deploying the pods, we should have few docker images in our repository and try to pull these images from that repository.

Please use the following link to create docker images.

_Prerequisites:_
1) User should have docker hub login.
2) Docker engine and Kubernetes should be running in the VM/Baremetal.

**Docker Login**
`root@megam-2:~# `
`root@megam-2:~# docker login`
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
`Username: xxxxxxxx`
`Password: `
`Login Succeeded`
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
root@megam-2:~# ###########NOW NEED TO VIEW THE config.json file##########
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# cat ~/.docker/config.json`
`{`
	`"auths": {`
		`"https://index.docker.io/v1/": {`
			`"auth": "cHJhY.........bTEyMyQ="`
		`}`
	`},`
	`"HttpHeaders": {`
		`"User-Agent": "Docker-Client/17.12.1-ce (linux)"`
	`}`
`}root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
################Now Create a Secret in the cluster that holds your authorization token############
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# kubectl create secret docker-registry regcred --docker-server=https://index.docker.io/v1/  --docker-username=xxxxx --docker-password=xxxxx --docker-email=xxxxx@gmail.com`
`secret "regcred" created`
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
############Inspecting the Secret regcred##########
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# **kubectl get secret regcred --output=yaml**`
`apiVersion: v1`
`data:`
  `.dockerconfigjson: eyJhdXRocyI6eyJodHRwczovL2luZGV4LmRvY2tlci5pby92MS8iOnsidXNlcm5hbWUiOiJwcmFiaHVkb3NzIiwicGFzc3dvcmQiOiJ0ZWNobTEyMyQiLCJlbWFpbCI6InBycmFidUBnbWFpbC5jb20iLCJhdXRoIjoiY0hKaFltaDFaRzl6Y3pwMFpXTm9iVEV5TXlRPSJ9fX0=`
`kind: Secret`
`metadata:`
  `creationTimestamp: 2018-07-11T18:50:09Z`
  `name: regcred`
  `namespace: default`
  `resourceVersion: "2091883"`
  `selfLink: /api/v1/namespaces/default/secrets/regcred`
  `uid: 3c6569b9-....-11e8-....-90e2baf04afc`
`type: kubernetes.io/dockerconfigjson`
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~#` 
#########To understand what is in the .dockerconfigjson field, convert the secret data to a readable format:###########
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# kubectl get secret regcred --output="jsonpath={.data.\.dockerconfigjson}" | base64 -d`
`{"auths":{"https://index.docker.io/v1/":{"username":"xxxx","password":"xxxx","email":"xxxx@gmail.com","auth":"cHJhYmh1ZG9zxxxxobTEyMyQ="}}}root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `
`root@megam-2:~# `


After the Docker hub info has been provided and regcred has been created, now we are good to create a pod from our repository.
The following is the sample.yaml file which we will be using to create a pod.

`apiVersion: v1`
`kind: Pod`
`metadata:`
  `name: apache-server`
`spec:`
  `containers:`
  `- name: apache-server`
    `image: xxxx/yyy:apache-server`
  `imagePullSecrets:`
  `- name: regcred`

where xxxx/yyy is the public or private registry from one's docker hub.
_If we do not mention the public or private registry xxxx/yyy we get the following error while creating a pod._
_`root@megam-1:~# kubectl create -f sample.yaml _`
`_pod "apache-server" created_`

_but, if we do kubectl get pod apache-server, we see_

_`root@megam-1:~# kubectl get pod apache-server_`
`_NAME          READY     STATUS             RESTARTS   AGE_`
`_apache-server   0/1       ImagePullBackOff   0          20s_`

_and, if we do describe pod, we might get the following output,_

_`root@megam-1:~# kubectl describe pod apache-server_`

`_Events:_`
  `_Type     Reason                 Age               From               Message_`
  `_----     ------                 ----              ----               -------_`
  `_Normal   Scheduled              2m                default-scheduler  Successfully assigned private-reg to megam-1_`
  `_Normal   SuccessfulMountVolume  2m                kubelet, megam-1   MountVolume.SetUp succeeded for volume "default-token-5hsdx"_`
  `_Normal   Pulling                42s (x4 over 2m)  kubelet, megam-1   pulling image "techm-apache-server"_`
  `_Warning  Failed                 41s (x4 over 2m)  kubelet, megam-1   **Failed to pull image "techm-apache-server": rpc** error: code = Unknown desc = Error response from daemon: repository techm-apache-server not found: does not exist or no pull access_`
  `_Warning  Failed                 41s (x4 over 2m)  kubelet, megam-1   Error: ErrImagePull_`
  `_Normal   BackOff                29s (x6 over 2m)  kubelet, megam-1   Back-off pulling image "techm-apache-server"_`
  `_Warning  Failed                 29s (x6 over 2m)  kubelet, megam-1   Error: ImagePullBackOff_`


If we include the registry in the yaml file provided above, pod will be created as shown below.

`root@megam-1:~# kubectl create -f sample.yaml `
`pod "apache-server" created`
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# kubectl get pod apache-server`
`NAME          READY     STATUS              RESTARTS   AGE`
`apache-server   0/1       ContainerCreating   0          4s`
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# `
`root@megam-1:~# kubectl get pod apache-server`
`NAME          READY     STATUS    RESTARTS   AGE`
`apache-server   1/1       Running   0          21s`
`root@megam-1:~# `

Container is finally created.

If we do describe pod, we get the following output in the events

r`oot@megam-1:~# kubectl describe pod apache-server`

`Events:`
  `Type    Reason                 Age   From               Message`
  `----    ------                 ----  ----               -------`
  `Normal  Scheduled              18s   default-scheduler  Successfully assigned private-reg to megam-1`
  `Normal  SuccessfulMountVolume  18s   kubelet, megam-1   MountVolume.SetUp succeeded for volume "default-token-5hsdx"`
  `Normal  Pulling                17s   kubelet, megam-1   pulling image "prabhudoss/techm:techm-apache-server"`
  `Normal  Pulled                 5s    kubelet, megam-1   Successfully pulled image "prabhudoss/techm:techm-apache-server"`
  `Normal  Created                5s    kubelet, megam-1   Created container`
  `Normal  Started                5s    kubelet, megam-1   Started container`



