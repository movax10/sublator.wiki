1. Setup Openshift account
  * Create openshift account: [https://www.openshift.com/app/account/new](https://www.openshift.com/app/account/new)
  * Setup openshift command line tools: [https://developers.openshift.com/en/managing-client-tools.html](https://developers.openshift.com/en/managing-client-tools.html). 

    Don't remember to generate ssh key!

    ``` $ rhc setup```

    ``` Login to openshift.redhat.com: user@example.com```
    ``` Password: password```

    ``` OpenShift can create and store a token on disk which allows to you to access the server without using your password. The key is stored in your home directory and should be kept secret. You can delete the key at any time by running 'rhc logout'.```
    ``` Generate a token now? (yes|no) yes```
    ``` Generating an authorization token for this client ... lasts about 1 day```

    ``` Your public ssh key must be uploaded to the OpenShift server to access code.
    ``` Upload now? (yes|no) yes```

    ``` Since you do not have any keys associated with your OpenShift account, your new key will be uploaded as the 'default' key```

    ``` Uploading key 'default' from ~\.ssh\id_rsa.pub ... done```

    ``` Checking for a domain ... none```

    ``` Your domain is unique to your account and is the suffix of the public URLs we assign to your applications. You may configure your domain here or leave it blank and use 'rhc domain create' to create a domain later. You will not be able to create applications without first creating a domain.```

    ``` Please enter a domain (letters and numbers only) |<none>|: mydomain```
    ``` Your domain name 'MyDomain' has been successfully created```

  * After you setup openshift CL tools, ssh key and domain create your application(tomcat7 java application for me):

    ``` $ rhc create-app myapp jbossews-2.0```

        After app created you can see following information:

    ``` Application Options```
    ``` -------------------```
    ``` Domain:     mydomain```
    ``` Cartridges: jbossews-2.0```
    ``` Gear Size:  default```
    ``` Scaling:    no```

    ``` Creating application 'myapp' ... done```


    ``` Waiting for your DNS name to be available ... done```

    ``` Cloning into 'myapp'...```
    ``` The authenticity of host 'myapp-mydoain.rhcloud.com (11.11.11.223)' can't be established.```
    ``` RSA key fingerprint is cc:cc:77:cc:cc:cc:02:c7:72:7c:cc:cc:c0:90:88:c7.```
    ``` Are you sure you want to continue connecting (yes/no)? yes```
    ``` Warning: Permanently added 'myapp-mydomain.rhcloud.com,11.11.11.223' (RSA) to the list of known hosts.```

    ``` Your application 'myapp' is now available.```

    ```   URL:        http://myapp-mydomain.rhcloud.com/```
    ```   SSH to:     00eb0b0b0000e00a00000000@myapp-mydomain.rhcloud.com```
    ```   Git remote: ssh://00eb0b0b0000e00a00000000@myapp-mydomain.rhcloud.com/~/git/myapp.git/```
    ```   Cloned to:  /Users/myuser/Programming/myapp/```

    ``` Run 'rhc show-app myapp' for more details about your app.```

2. Setup Travis CL tools:
    