# Demo details
## Clojurescript

Serverless function handlers are written with clojurescript except examples which are used to demonstrate that deployment of other handler types still works with this plugin. Only manual installation of Boot is required for demo. Other dependencies are pulled by boot.

## Serverless

Original Hedge wrapped user supplied handlers with service specific code and deployed code to Azure. To re-use existing code/frameworks current Hedge uses Serverless Framework to construct build instructions from serverless.yml and for deployment.

In future when Hedge supports other input/output/trigger types than HTTP this decision ...

# Installation steps
## Install boot

Boot it required to build Clojurescript project. Serverless-hedge-plugin will invoke boot when compilation is needed for package/deployment.

1. See https://github.com/boot-clj/boot#install for installation details.

## Setup credential

Credential are required for deployment. This demo uses AWS as backend. 

1. See https://serverless.com/framework/docs/providers/aws/guide/credentials/ for details

## Setup demo project

1. Clone example project with `git clone https://github.com/jikuja/hedge-example-aws.git`
2. Change working directory with `cd hedge-example-aws`
3. Install javascript dependencies with `npm install` command
4. (optional) Change service name in `serverless.yml` file.

## Deployment

1. Execute command `serverless deploy` to deploy project. Serverless will output API endpoint URLs and other information as a result

## API endpoint testing

TODO: write or just use the script

## Deployment part 2

1. Change e.g. src/hander/core.cljs line 40
2. Redeploy single function with command `serverless deploy -f hello`
3. Recheck API endpoint result

## Profit?


# Future plans

* Support other input/output/trigger types
* Support Stream/Files etc
* Support cloud provider specific tools
