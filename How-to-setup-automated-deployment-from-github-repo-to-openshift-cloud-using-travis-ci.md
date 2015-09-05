1. Setup Openshift account
  * Create openshift account: [https://www.openshift.com/app/account/new](https://www.openshift.com/app/account/new)
  * Setup openshift command line tools: [https://developers.openshift.com/en/managing-client-tools.html](https://developers.openshift.com/en/managing-client-tools.html). 

    Don't remember to generate ssh key!

    ``` $ rhc setup```

    ``` Login to openshift.redhat.com: user@example.com
        Password: password```

    ``` OpenShift can create and store a token on disk which allows to you to access the server without using your password. The key is stored in your home directory and should be kept secret. You can delete the key at any time by running 'rhc logout'.
       Generate a token now? (yes|no) yes
       Generating an authorization token for this client ... lasts about 1 day```

4. after you create 