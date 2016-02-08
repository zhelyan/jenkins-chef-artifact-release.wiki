
# The story in pictures

## Authenticate with the Chef server

#### - Configure using knife/client rb file


![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/add_credentials.png)

#### - Confirm the auth succeeded


![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/credentials.png)


## Configure your job

#### - Build parameter - List Chef enviroments

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/job_env_cfg.png)

#### - Build wrapper - Save details to data bag item

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/job_wrapper_cfg.png)

## Run the job

#### - Environments pulled from the Chef server

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/env_list.png)

#### - Console output

**NOTE:: The wrappper only updates the DBI, how you run Chef on the remote servers is up to you; in the simplest case this would be a build step like::**

```
  knife ssh "chef_environment:$ENV AND role:myapp 'sudo chef-client'" 

```

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/console.png)

#### - Data bag item

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/server.png)



## See the report


#### - Project page - Environment report link

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/project.png)

#### - Environment Report page

![image](https://github.com/zhelyan/jenkins-chef-wrapper/wiki/media/report.png)
