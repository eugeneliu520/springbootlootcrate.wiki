 There are two type of deploy strategies for executing the deployment.
One is OFFLINE_FIRST_RELOAD,the other is ONLINE_FIRST_RELOAD.
* OFFLINE_FIRST_RELOAD 
    * means the deploy will offline the context first. this means the service will temporarily offline.But because of the deployment is done in batches,this won't cause any problems.
* ONLINE_FIRST_RELOAD
    * means the deploy will load the context first. this means there will be two same business context. 