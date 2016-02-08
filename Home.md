
# The story in pictures

## Authenticate with the Chef server

#### - Configure using knife/client rb file


![image](media/add_credentials.png)

#### - Confirm the auth succeeded


![image](media/credentials.png)


## Configure your job

#### - Build parameter - List Chef enviroments

![image](media/job_env_cfg.png)

#### - Build wrapper - Save details to data bag item

![image](media/job_wrapper_cfg.png)

## Run the job

#### - Environments pulled from the Chef server

![image](media/env_list.png)

#### - Console output

**NOTE:: The wrappper only updates the DBI, how you run Chef on the remote servers is up to you; in the simplest case this would be a build step like::**

```
  knife ssh "chef_environment:$ENV AND role:myapp 'sudo chef-client'" 

```

![image](media/console.png)

#### - Data bag item

![image](media/server.png)



## See the report


#### - Project page - Environment report link

![image](media/project.png)

#### - Environment Report page

![image](media/report.png)
