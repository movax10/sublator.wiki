1. Setup Openshift account
  * Create openshift account: [https://www.openshift.com/app/account/new](https://www.openshift.com/app/account/new)
  * Setup openshift command line tools(Install Ruby if you don't): [https://developers.openshift.com/en/managing-client-tools.html](https://developers.openshift.com/en/managing-client-tools.html). 

    Don't forget to generate ssh key!

    ```
$ rhc setup

Login to openshift.redhat.com: user@example.com
Password: password

OpenShift can create and store a token on disk which allows to you to access the server without using your password. The key is stored in your home directory and should be kept secret. You can delete the key at any time by running 'rhc logout'.
Generate a token now? (yes|no) yes
Generating an authorization token for this client ... lasts about 1 day

Your public ssh key must be uploaded to the OpenShift server to access code.
Upload now? (yes|no) yes

Since you do not have any keys associated with your OpenShift account, your new key will be uploaded as the 'default' key

Uploading key 'default' from ~\.ssh\id_rsa.pub ... done

Checking for a domain ... none

Your domain is unique to your account and is the suffix of the public URLs we assign to your applications. You may configure your domain here or leave it blank and use 'rhc domain create' to create a domain later. You will not be able to create applications without first creating a domain.

Please enter a domain (letters and numbers only) |<none>|: mydomain
Your domain name 'mydomain' has been successfully created   
    ```

  * After you setup openshift CL tools, ssh key and domain create your application(tomcat7 java application for me):

    ```
$ rhc create-app myapp jbossews-2.0
    ```

  * After app created you can see the following information:

    ```
Application Options   
-------------------   
Domain:     mydomain   
Cartridges: jbossews-2.0   
Gear Size:  default   
Scaling:    no   

Creating application 'myapp' ... done   


Waiting for your DNS name to be available ... done   

Cloning into 'myapp'...   
The authenticity of host 'myapp-mydomain.rhcloud.com (11.11.11.223)' can't be established.   
RSA key fingerprint is cc:cc:77:cc:cc:cc:02:c7:72:7c:cc:cc:c0:90:88:c7.   
Are you sure you want to continue connecting (yes/no)? yes   
Warning: Permanently added 'myapp-mydomain.rhcloud.com,11.11.11.223' (RSA) to the list of known hosts.   

Your application 'myapp' is now available.   

URL:http://myapp-mydomain.rhcloud.com/
SSH to:     00eb0b0b0000e00a00000000@myapp-mydomain.rhcloud.com
Git remote: ssh://00eb0b0b0000e00a00000000@myapp-mydomain.rhcloud.com/~/git/myapp.git/
Cloned to:  /Users/myuser/Programming/myapp/

Run 'rhc show-app myapp' for more details about your app.
    ```

    Remember your known hosts:

    ```
myapp-mydomain.rhcloud.com,11.11.11.223
    ```

    and your ssh path:

    ```
00eb0b0b0000e00a00000000@myapp-mydomain.rhcloud.com
    ```

2. Setup Travis CL tools:

  ```
$ gem install travis
  ```

3. Go to you repository path

  ```
$ cd ~/myproject
  ```

  or clone it from github if you didn't

  ```
$ git clone https://github.com/myname/myproject && cd myproject
  ```

4. Create travis configuration file:

  ```
$ touch .travis.yml
  ```

5. For java webapp configuration add the following lines to .travis.yml:

  ```
language: java
install: mvn clean install -Dmaven.compiler.target=1.7 -Dmaven.compiler.source=1.7
  -DskipTests=true
script: mvn test -Dmaven.compiler.target=1.7 -Dmaven.compiler.source=1.7
addons:
  ssh_known_hosts:
  - myapp-mydomain.rhcloud.com
  - 11.11.11.223
after_success:
- chmod 600 ~/.ssh/id_rsa
- eval "$(ssh-agent)"
- ssh-add
- export SSHPASS=$DEPLOY_PASS
- scp /home/travis/build/myname/myproject/target/ROOT.war $DEPLOY_USER@$DEPLOY_HOST:$DEPLOY_PATH
  ```

6. Now we need to add encrypted variables:

  ```
$ travis encrypt DEPLOY_HOST=myapp-mydomain.rhcloud.com --add
$ travis encrypt DEPLOY_PATH=./jbossews/webapps/ --add
$ travis encrypt DEPLOY_USER=00eb0b0b0000e00a00000000 --add
  ```

  We take DEPLOY_HOST and DEPLOY_USER from your ssh path: 

  ```
00eb0b0b0000e00a00000000@myapp-mydomain.rhcloud.com
  ```

7. Add encrypted ssh key file:

  ```
travis encrypt-file ~/.ssh/id_rsa --add
  ```

8. Now your travis.yml file looks like this:

  ```
language: java
install: mvn clean install -Dmaven.compiler.target=1.7 -Dmaven.compiler.source=1.7
  -DskipTests=true
script: mvn test -Dmaven.compiler.target=1.7 -Dmaven.compiler.source=1.7
addons:
  ssh_known_hosts:
  - myapp-mydomain.rhcloud.com
  - 11.11.11.223
env:
  global:
  - secure: UZXBtKG7vxUVCpZwLg4KCcdEBL/E5JbQKXDSX/gqT1P3sk/n0jaPODLdvwpMMdUpK01vHZ3fQJpKX293EduIHYcKNf6V0/l6nJgyMGXdjDFjVlWOAMQ6HIK3MH6+X8FjvmmEidYItHkae8H/NbK/bR0mHBLbXLN53i2WduSCjRdPFGpA/0WnxIplEKRkCI6Ih5OD1dwRRtAIBmVMwpMue7cRvr1Quwjc+iAhegT7OR6AuDpmUlH9pMiazGuezPNdXUatnRBxRJddOEvWsrCenidOWNaH47CheO8Vld24uJoYQn0fQE8vTDb130oWSsMiAA/RqvigsohyiQTqA0Wq2D7zmTjB+jDyA+Miw1sZHB3eCZaS5kxAZwgaOx+Im/PyviyeMNPeQ45Tx17g1sLlvwBvOaLBzxE9nQWpDjcZIqTUjcAIzj93/kJODWFeOpvjG0g1iKkjYGQDftzI+zTOZkFHqpc/550FtplGLJqzy44f47bzseZh3VTsTHWoSB5FJG5LE6jXsAk8BYXZxe9o6KNB89TWIt3qcyapQzbqkNkLwW9OL+h+XFjbtNiHaheWyFs1yYbPAHZbzFNZKXbT3iB9Q8HdYMUY33aRwc0ysZoJmnRF25k6KL/1L/U1hJooJYIasBDAhqJZ/UxklQFShOXAYexCf4cjxv6PkzBGkBw=
  - secure: gZktVTsJEayXWIdhartq56VKktaNm4sVAXJAj5AqAM5MSGNMVTYiA9C1Br1yxvOf8xgx8HfvShygHe9ocVzug4XKET/4ZWGimKMVKFKduyiL3H4e06rHIE4Pzy1135m+zTXHSkXggFUwB7IZC6h/vNDsG53ou2hjGKMgJGlkLWOHXJeqLiPFDncJKBX/b7449/m70GYbMMBTP3I3pDfU3QExNSmv2QqY4pBoh38tkckfezbB2ykRqlSh/ODNCDxzarRmBJ4G3jg0tj3hdnl95999dayotFddV7+r8WwqQgucZZPqQNVR3cXYQ3snLDxwddz58r1BRNatSQ4aLL4dHBoryQsvYfRnrUPlTVdgTUuv9InoIltfCMT57BWLXZZriX4C4clMva++8vt/jRtBrfjQk8dITTJY62OFu9rNvbRieJlcXFIEjjpOntmNqZdhGSBgz6CNCq2HP506+YGF7Bn2LYe4jVNsAWYY4egkiMkhuY4zVg0D8VMTt8l+XwySPOrWVsG2LrUSu63wDfLs41Nmrf89JahWRNBsDByXtu1tbVclgaP1xcy0aMfzIB3ihEPw6/f2RPr6M0FsZ+C4mNlsPzhwsVtqOfOOBCSZZDDh9hbBXkXOMY90W1I9opqa4P+dHTpmQ3/FnbHpg07GrlJ9R0s+G4ol0gC+a72/sjo=
  - secure: qocQw09+Vi2TNEawOVBubugthenMBLxHy0UW8umIknLJp26mAF7OVRmYqTnzKfPETB4Fp0NP63ix6NKr3UCqB33Zx141Si2xTkgbPAPlzUB9EBKsCiRsQdV8wVUt0VkhIYcFpK9eqbkK/laEfo0lwExTHdZSYLO5yG7FiKfIYZTLEPfltRN5HJzuZWQ5PdVINMMg5gkn1JwJ9lGtpLxkS5RuaTzRXiWfJo0U4A6wNWikmGII0AxOuN+SIi7ikH0Okr+A8cy2dWlvQwXiFr+lNxXNPNt8qilWbcGlvpxHl9VqvEseU+uPzoeFfEMkWHYOJFmsZQDFmzj1e7ZkGTP5RmB2dpZctj+XtNtD4ClP2eoQ1AAhOm0FbzUhd7xr/NRzK3WY902CyzU3FI45o4TUXIA+pr2gLY9iiqln3MvOEvUd4FPEaDUTo9PVg+ppMB/zQnup29k0D4Jv661QQRILA4JW/ZlU0H2Gm5MVs0l2GlVAspMyviCYld0M79fUg3ZWVnUtjuKnbjvFcHudrbvgxzB8uZAzYiSbN66xAnEzWKbHnN43nSVNuAC5PRTm6loovtc46561nvqQayroF6G4pwLFnNkXDmw8oVOV+6wj11MdK41Ul25II+ffcUwMyzkQSh/b0n/EPkggkycLoGJMDpe5d/U75uQeow+Qm5CLT9o=
after_success:
- chmod 600 ~/.ssh/id_rsa
- eval "$(ssh-agent)"
- ssh-add
- export SSHPASS=$DEPLOY_PASS
- scp /home/travis/build/myname/myproject/target/ROOT.war $DEPLOY_USER@$DEPLOY_HOST:$DEPLOY_PATH
before_install:
- openssl aes-256-cbc -K $encrypted_5c31a1050f8e_key -iv $encrypted_5c31a1050f8e_iv
- in id_rsa.enc -out ~\/.ssh/id_rsa -d
  ```

  You need to fix this line(it looks like bug):

    before:

    ```
- in id_rsa.enc -out ~\/.ssh/id_rsa -d
    ```

    after(backslash deleted):

    ```
- in id_rsa.enc -out ~/.ssh/id_rsa -d
    ```

9. Add .travis.yml and ssh encrypted key to git:

  ```
$ git add .travis.yml id_rsa.enc
$ git commit -m "travis openshift deployment"
$ git push origin master
  ```

9. Add github yourproject to travis and enjoy automated deployment after each commit.