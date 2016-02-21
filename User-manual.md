Instructions on how to use this cookbook to bootstrap a chatops server, for n00bs.

## Step 1. Run a Chef Server

You can run your own chef server, or use the hosted chef server from opscode by creating an account [here](https://manage.chef.io/signup).

## Step 2. Create a chef repo

If you are using the hosted version of chef, you can download it directly from the management console.
Read more about it [here](https://docs.chef.io/chef_repo.html). Go to the chef repo directory before
continuing with the rest of the steps.

## Step 3. Create a role

This is where you will set attributes for your node and assign the run list to your node.
Create a file at `./roles/chatops_server.rb` with the following content:

```ruby
name "chatops_server"
description "Acme Pvt Ltd's installation of the Codemancers chatops suite"
run_list "recipe[chatops_deployer]"
override_attributes({
  "chatops_deployer" => {
    "vault" => "acme_chatops_vault",
    "private_docker_registry" => { "hostname" => "acme.dockerhub" }
  }
})
```

Using knife, upload the role to the chef server:

```
$ knife role from file roles/chatops_server.rb
```

## Step 4. Set secrets using chef-vault

Create a file named `secrets.json` with the following content:

```json
{
  "github_bot_oauth_token": "e2232375183bf723aec62a465727aasdsadasd2c",
  "github_webhook_secret": "asdfasdadadadsd1asdad3340e96dfbd6632322",
  "hubot_env": {
    "HUBOT_SLACK_TOKEN": "getthisfromslack"
  },
  "private_docker_registry_username": "hello",
  "private_docker_registry_password": "password123"
}
```

Now use this json file to create a vault item in chef server:

```
$ knife vault create -M client -A <chef server username> acme_chatops_vault secrets -J secrets.json
```

## Step 5. Upload chatops_deployer cookbook

Add `chatops_deployer` to Berksfile so that it looks like this:

```
source "https://supermarket.chef.io"

cookbook "chatops_deployer", github: 'code-mancers/chef_chatops_deployer'
```

Now run the following in order:

```
$ berks install
$ berks upload
```

The first step resolves cookbook dependencies and locks them down in `Berksfile.lock` file.
The second step upload all cookbooks to the chef server. This may take a few minutes.

Rub your fingers like a mad scientist before proceeding to the next step.

## Step 5. Bootstrap your node

Assuming you are on AWS, create the EC2 instance using the AWS console. Open the following TCP ports:

1. 8000 - for the chatops_deployer app
2. 8001 - for docker_auto_build app
3. 9001 - for frontail to tail the logs
4. 8080 - for hubot
5. SSH
6. HTTP

Now get the IP address (say 1.2.3.4) , and run the following command:

```
$ knife bootstrap --bootstrap-vault-item 'acme_chatops_vault:secrets' -i ~/ssh_key.pem -N acme-chatops -r 'role[chatops_server]' -x ubuntu --sudo 1.2.3.4
```

Done!