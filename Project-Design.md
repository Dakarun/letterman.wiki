# Overview
Letterman aims to make hosting accessible to everyone. By using cloud servers Letterman can reduce cost compared to traditional hosting. In addition it puts the users in full control of their servers.
![High level overview](https://github.com/Dakarun/letterman/blob/main/docs/img/letterman-high-level.png)

## Provisioning Letterman
### Terraform
### Helm
## Execution modes
### Local
### Distributed
#### Load balancing

# Components
## API Server
### Launching a server
![ERD](https://github.com/Dakarun/letterman/blob/main/docs/img/letterman-launch-server-request.png)
### Updating a game server
## Webserver
### Authentication
### Authorization
## Providers
Similar to tools such as [Terraform](https://www.terraform.io/) or [Airflow](https://github.com/apache/airflow) Letterman uses the concept of providers to provision resources to a variety of environments.

### AWS
The first provider to be implemented is AWS. The API process will rely on the IAM role created by Terraform during provisioning to grant the appropriate access to create, manage and terminate instances. S3 permissions will be given to manage backups of games and to store files used for custom bootstrapping actions.

### Kubernetes
A great way to support running servers in multiple clouds is through kubernetes. This option is not recommended for small communities due to the overhead of running kubernetes.

## Bootstrapping
Once an instance is launched it needs to be bootstrapped in order to install the required dependencies to run a server and apply the necessary configuration. Letterman uses [Ansible](https://github.com/ansible/ansible) in order to perform bootstrapping actions.
![Bootstrapping workflow](https://github.com/Dakarun/letterman/blob/main/docs/img/letterman-bootstrapping.png)

### Defining custom bootstrap actions
Though it's becoming less common there are still many games which support mods. Since it's challenging to support mods or other customization for every single game we should instead offer a way for users to add custom bootstrapping actions to their servers.

## Discord Bot
The bot provides functionality to provision and manage servers, however the bot process itself does perform these actions. The bot will make requests to the API server to perform game server actions. In essence it mainly deals with making requests and parsing data.

## Datastore
Letterman relies on a datastore to keep track of the state of the servers running. Using a persistent datastore reduces the number of requests that need to be made to the configured provider. In addition persisting the data somewhere external to the Letterman processes will allow the API process to be run in a distributed manner if desired.
![ERD](https://github.com/Dakarun/letterman/blob/main/docs/img/letterman-db.png)

### SQLite
SQLite is only supported in local mode.

### MySQL
For now MySQL will be the only externally supported to reduce the overhead of the project. The goal is to support more types of datastores when the project gains more traction.