# Demo details
## Clojurescript

Serverless function handlers are written with clojurescript except examples which are used to demonstrate that deployment of other handler types still works with this plugin. Only manual installation of Boot is required for demo. Other dependencies are pulled by boot.

## Serverless

Original Hedge wrapped user supplied handlers with service specific code and deployed code to Azure. To re-use existing code/frameworks current Hedge uses Serverless Framework to construct build instructions from serverless.yml and for deployment.

In future when Hedge supports other input/output/trigger types than HTTP this decision should decrease amount of work when cloud platforms are updated.

## Requirements for the demo

 * Linux or OS X. Windows subsystem for Linux might work. Not tested
 * [Boot](http://boot-clj.com/). Link to guide is given in this article
 * AWS credentials. Non-root user token and access key recommended

# Installation steps
## Install boot

Boot it required to build Clojurescript project. Serverless-hedge-plugin will invoke boot when compilation is needed for package/deployment.

1. See https://github.com/boot-clj/boot#install for installation details.

## Install Hedge

```bash
git clone https://github.com/siilisolutions/hedge.git
cd hedge
git checkout aws
cd boot && boot build-jar && cd ..
cd library && boot build-jar && cd ..
```

Temporary step. Not needed when new Hedge release is in Clojars.

## Setup credentials

AWS credentials are required for deployment.

1. See https://serverless.com/framework/docs/providers/aws/guide/credentials/ for details

## Setup demo project

1. Clone example project with `git clone https://github.com/jikuja/hedge-example-aws.git`
2. Change working directory with `cd hedge-example-aws`
3. Install javascript dependencies with `npm install` command
4. (optional) Change service name in `serverless.yml` file.

## Local invocation

It is possible to test serveless functions locally before deployment.

* Run `serverless invoke local -f hello -p scripts/local-invoke-plain.json` to invoke serverless function `hello` locally.
* Run `serverless invoke local -f calc -p $(scripts/changeQS.js 'op=-&value1=11&value2=2')` to invoke `calc` locally

Note: Serverless framework (and AWS) requires sane payload to test functions.

Note 2: You should write own scripts or input data to generate local payloads. `scripts/changeQS.js` works but
is not perfect solution.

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
