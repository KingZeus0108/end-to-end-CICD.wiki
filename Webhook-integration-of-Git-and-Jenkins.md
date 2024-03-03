# Webhook integration of GIT on Jenkins

create a Git hub token that you can use as the credentials in the jenkins UI. (setting>developer>token)
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/738d6e16-9a9f-4cf7-b358-1acf0fe39fd3)

select the "username name and password" 
add the user name : kingzeus
password as git token: <>

once the above is done, generate a checkout snippet from the groovy by using the git link and the cred that you added.
paste snippet in the stage portion of the pipeline.
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/6b1943ce-07f8-4a7c-9d17-6fb061b6da55)

# creating a webhook

under the project that you want to create a webhook, got to setting, find webhook on the LHS of the screen and add webhook
You need to add the Jenkins url and add "github-webhook"

![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/37303e6b-af03-4ed1-8d21-651b0063735d)

once the webhook is active, we need to configure the pipeline for trigger
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/10c1d07b-8efa-4ae6-8153-4e310cd1406e)

NOTE: Webhook is on the git side, we just need to create it and on every commit to that git-link, it will send a post request that will trigger our build.