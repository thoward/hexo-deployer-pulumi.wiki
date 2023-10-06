In the vast world of static site generators, [Hexo] stands out because it is so easy to get started with and to extend with plugins. But this article isn't *really* about Hexo, rather it's about [Pulumi] and its powerful [Automation API](https://www.pulumi.com/automation/) that makes doing things like writing an [Amazon S3](https://aws.amazon.com/s3/) deployment plugin super easy to accomplish. 

## Goals

In this article we will build a plugin for the Hexo static-site generator that uses the [Pulumi Automation API](https://www.pulumi.com/automation/) to deploy a static site to [Amazon S3](https://aws.amazon.com/s3/).

This article is intended for intermediate users of Pulumi who are interested in learning how to use the Automation API and are comfortable authoring Node.js code. 

## What is the Pulumi Automation API?

[Pulumi] is an infrastructure-as-code (IaC) tool used to define and manage cloud resources using the programming languages that you already know and love. The [Pulumi Automation API](https://www.pulumi.com/automation/) is a powerful feature that allows you to run Pulumi programs directly from code, enabling you to automate infrastructure deployments, updates, and many other tasks.

## What is Hexo? 

[Hexo] is a fast and simple static-site generator, powered by Node.js. It has a wide range of [plugins](https://hexo.io/docs/plugins) making it very flexible to use for everything from blogs, technical documentation, and product websites. 

## Before you start: Getting setup with Pulumi, AWS, and Hexo

If you've never used Pulumi with AWS before, follow [these instructions](https://www.pulumi.com/docs/clouds/aws/get-started/) to get your environment setup. 

After that, its time to [install Hexo](https://hexo.io/docs/). The [Hexo docs](https://hexo.io/docs/) cover all the details, but it should be as simple as `npm install hexo-cli -g` in most environments.

### Prerequisites

- [Install and configure Pulumi for use with AWS](https://www.pulumi.com/docs/clouds/aws/get-started/)
- [Install and configure Node.js](https://heynode.com/tutorial/install-nodejs-locally-nvm/)
- [Install and configure Hexo](https://hexo.io/docs/)

## Create a simple Hexo website

Hexo defaults to a blog-style site, so lets start by creating one of those:

```sh
$ hexo init blog
$ cd blog
$ npm install
$ hexo server
```

If all goes well this should result in a locally running webserver hosting a website at http://localhost:4000/

## Create a Hexo deployment plugin

Here's where it gets interesting. We are going to craft a simple Node.js module that will extend Hexo to be able to deploy to Amazon S3, using the [Pulumi Automation API](https://www.pulumi.com/automation/). 

We'll build it step-by-step here, but you can also just go browse the finished code in the [thoward/hexo-deployer-pulumi](https://github.com/thoward/hexo-deployer-pulumi) git repo.

### STEP 1: Create a Node module

To start, lets make a new directory, and [initialize a Node module](https://docs.npmjs.com/creating-node-js-modules) in it.

```sh
$ mkdir hexo-deployer-pulumi
$ cd hexo-deployer-pulumi
$ npm init
```

> NOTE: For Hexo to be able to find and use your plugin, it needs to be named `hexo-<something>`. For the purposes of this article, we'll use `hexo-deployer-pulumi`. Read more about that in the [Hexo Plugin docs](https://hexo.io/docs/plugins).

### STEP 2: Create the plugin scaffolding

Plugins for Hexo are pretty flexible, but a well organized code layout will make it easier to stay organized. 

Create the module entry point:

**Example**: Hexo Deployment Plugin `index.js`  
```js
hexo.extend.deployer.register('pulumi', require('./lib/deployer'));
```
This one-liner tells Hexo to add a plugin for the CLI's `deploy` subcommand, of type `pulumi`, and loads the code from the `lib/deployer.js` file to implement it. 

Let's go ahead and create that file, with the following contents:

**Example**: Hexo Deploy Plugin `lib/deployer.js` 
```js
// Hexo plugin using the Pulumi Automation API to deploy to Amazon S3
module.exports = async function(args) {
    // TODO: Handle args from Hexo's _config.yml
    // TODO: Define the Pulumi Stack as an inline program
    // TODO: Execute the Pulumi program via the Automation API
};
```

This sets up the basic interface for the plugin, with an outline for the needed code to implement it.

### STEP 3: Handle Hexo Configuration

Hexo uses a file called `_config.yml` which contains the configuration for the deploy phase. Let's take a look at that real quick. Inside that file you should see a section called `deploy`, similar to this:

**Example:** Default deployment config
```yaml
# Deployment
## Docs: https://hexo.io/docs/one-command-deployment
deploy:
  type: ''
```

We are going to be adding a deployment type called `pulumi`, and creating some options for the user to configure its behavior. Those options are just named values in the `deploy:` stanza and will be passed through to our plugin via the `args` parameter.

Let's add those configuration options now:

**Example:** Configuration for Pulumi deploy method
```yaml
# Deployment
## Docs: https://hexo.io/docs/one-command-deployment
deploy:
  type: pulumi
  bucket: testing-hexo-deploy
  region: us-west-1
  project: testing-hexo-deploy
  stack: public
```

Here we told Hexo to use the `pulumi` deploy plugin, and added a couple options to configure the name of the S3 bucket to create and the AWS region to deploy to. Also, there are options to name our Pulumi project and stack so that we can keep it organized in the Pulumi dashboard.

Now let's add some code to the `deployer.js` file to handle these arguments:

**Example:** `deployer.js` argument handling
```js
// Hexo plugin using the Pulumi Automation API to deploy to Amazon S3
module.exports = async function(args) {
    // Handle args from Hexo's _config.yml
    if (!args.hasOwnProperty('bucket')) {
        args.bucket = 'hexo-website';
    }

    if (!args.hasOwnProperty('region')) {
        args.region = 'us-east-1';
    }

    if (!args.hasOwnProperty('stack')) {
        args.stack = 'public';
    }

    if (!args.hasOwnProperty('project')) {
        args.project = 'hexo-website';
    }
  
    const contentDir = this.public_dir;

    // TODO: Define the Pulumi Stack as an inline program
    // TODO: Execute the Pulumi program via the Automation API
};
```

This section of code does a series of quick checks to see if the arguments have been configured in the `_config.yml` file, and if not, sets some sensible defaults. It also grabs the HTML output directory from the Hexo build via the `this.public_dir` property.

### STEP 4: Define the Pulumi stack

Now we are getting to the main point of the article: Pulumi programs. Yay! This next section of code will define a Pulumi stack full of AWS resources, via the [Automation API](https://www.pulumi.com/docs/using-pulumi/automation-api/).

These resource configurations will look very similar to what you'd see in a typical Pulumi program's `index.ts` file, but you'll notice a few differences: they are created within an inline program, and there is no associated `Pulumi.yaml` file.

First, lets install the Pulumi Node libraries that we'll need for this section:
```sh
$ npm install "@pulumi/pulumi"
$ npm install "@pulumi/aws"
```

Then add those module imports to the top of the `deployer.js` file:
```js
const pulumi = require("@pulumi/pulumi");
const aws = require("@pulumi/aws");
```

Now let's add some Pulumi-specific code, just below the argument handling section. This defines a set of arguments for our Pulumi Stack. We don't need much here, just the name of the project, the name of the stack, and a function with no parameters where we will define the Pulumi program's resource configs.

**Example**: Define the Pulumi stack structure
```js
    // Define the Pulumi Stack as an inline program
    const stackArgs = {
        stackName: args.stack,
        projectName: args.project,
        program: async () => {
            // TODO: Define the Pulumi stack as an inline program 
        }
    };
    // TODO: Execute the Pulumi program via the Automation API
};
```

Next, let's start creating the AWS resources we will need for the website deployment inside of that inline function. 

**Example**: Add the AWS Resources to the Pulumi Stack
```js
    // Define the Pulumi Stack as an inline program
    const stackArgs = {
        stackName: args.stack,
        projectName: args.project,
        program: async () => {
            // Define the Pulumi stack as an inline program 

            // set up the S3 bucket and necessary permissions
            const bucket = new aws.s3.Bucket(args.bucket, {
                website: {
                    indexDocument: "index.html",
                },
            });

            const ownershipControls = new aws.s3.BucketOwnershipControls("ownership-controls", {
                bucket: bucket.id,
                rule: {
                    objectOwnership: "ObjectWriter"
                }
            });

            const publicAccessBlock = new aws.s3.BucketPublicAccessBlock("public-access-block", {
                bucket: bucket.id,
                blockPublicAcls: false,
            });
            
            // TODO: Iterate over website files, creating bucket objects for them
        }
    };
    // TODO: Execute the Pulumi program via the Automation API
```

Ok, let's break that down a little bit before we go any further. In this section of code we have added three AWS resources: a bucket, and two permissions-related resources that we attach to the bucket, to make its contents accessible to the public. 

If you want to dig in deeper, here are the reference docs for the Pulumi AWS Resources API we're using here:
- [aws.s3.Bucket](https://www.pulumi.com/registry/packages/aws/api-docs/s3/bucket/)
- [aws.s3.BucketOwnershipControls](https://www.pulumi.com/registry/packages/aws/api-docs/s3/bucketownershipcontrols/)
- [aws.s3.BucketPublicAccess](https://www.pulumi.com/registry/packages/aws/api-docs/s3/bucketpublicaccessblock/)


> NOTE: Amazon S3 buckets recently had a significant security update which changed how all this works. Previously it was a little simpler to set this up by default, but that also meant it was less secure. Read about that change here: https://aws.amazon.com/blogs/aws/heads-up-amazon-s3-security-changes-are-coming-in-april-of-2023/

Next we are going do some tricker code. This section will iterate over the files generated by Hexo and create new S3 Bucket Objects for each one. We will also determine the [media type](https://en.wikipedia.org/wiki/Media_type) of each file so that it can be served correctly by S3. 

To do that, we'll need to add one more dependency via npm:
```sh
$ npm install mime-type
```

We'll also need to import that at the top of the file, as well as the built-in modules `fs` and `path`, so we can iterate over the file system: 

*Example:* Import `fs`, `mime-type`, and `path` modules 
```js
const fs = require('fs')
const mime = require('mime-types'); 
const path = require("path");
const pulumi = require("@pulumi/pulumi");
const aws = require("@pulumi/aws");
```

Ok, back to our inline Pulumi program. We will first setup the loop that recursively iterates over the files, and inside of that loop determine the media type, then create the S3 Bucket Objects.

**Example:** Iterate over the website files and create S3 Bucket Objects
```js
    // Define the Pulumi Stack as an inline program
    const stackArgs = {
        stackName: args.stack,
        projectName: args.project,
        program: async () => {
            // Define the Pulumi stack as an inline program 

            // set up the S3 bucket and necessary permissions
            const bucket = new aws.s3.Bucket(args.bucket, {
                website: {
                    indexDocument: "index.html",
                },
            });

            const ownershipControls = new aws.s3.BucketOwnershipControls("ownership-controls", {
                bucket: bucket.id,
                rule: {
                    objectOwnership: "ObjectWriter"
                }
            });

            const publicAccessBlock = new aws.s3.BucketPublicAccessBlock("public-access-block", {
                bucket: bucket.id,
                blockPublicAcls: false,
            });
            
            // Iterate over website files, creating bucket objects for them
            fs.readdirSync(contentDir, {withFileTypes: true, recursive: true}).forEach(file => {
                const fullPath = path.join(file.path, file.name);
                const relPath = path.join(path.relative(contentDir, file.path), file.name);
                const mimeType = mime.lookup(fullPath);
                if (file.isFile()) {
                    // create bucket object from file
                    const bucketObject = new aws.s3.BucketObject(relPath, {
                        bucket: bucket.id,
                        source: new pulumi.asset.FileAsset(fullPath),
                        contentType: mimeType,
                        acl: "public-read",
                    }, { dependsOn: publicAccessBlock });
                }
            })
            
            const bucketEndpoint = pulumi.interpolate`http://${bucket.websiteEndpoint}`;
            return {
                websiteUrl: bucketEndpoint
            }
        }
    }
```

Most of this is pretty straightforward, but there's one important point to note that relates to the Pulumi API. At the end of the block where we create the `aws.s3.BucketObject` there is an extra parameter passed in: `{ dependsOn: publicAccessBlock }`. This setting tells Pulumi that the `BucketObject` relies indirectly on the `BucketPublicAccessBlock`, which is responsible for enabling public access to its contents. If you omitted this setting, the attempt to grant `public-read` access to `index.html` would fail, as all S3 buckets and their objects are blocked from public access by default.

Read more about the `BucketObject` resource type and the `dependsOn` option here:
- [aws.s3.BucketObject](https://www.pulumi.com/registry/packages/aws/api-docs/s3/bucketobject/)
- [dependsOn](https://www.pulumi.com/docs/concepts/options/dependson/)

Finally, at the end of the inline Pulumi Program, we export the resulting bucket’s endpoint URL so you can easily browse to it.

### STEP 5: Execute the Pulumi program via the Automation API

Now that we have our Pulumi program set up and all the resources configured, we move on to the final portion of code where we execute the program via the Automation API. 

First, lets add an import for the Automation API called `auto`:
```js
const fs = require('fs')
const mime = require('mime-types'); 
const path = require("path");
const pulumi = require("@pulumi/pulumi");
const aws = require("@pulumi/aws");
const auto = require("@pulumi/pulumi/automation");
```

Then, below the `stackArgs` block, add in the following code:

**Example**: Executing the Pulumi program via the Automation API
```js
    // create (or select if one already exists) a stack that uses our inline program
    console.info("initializing stack...");
    const stack = await auto.LocalWorkspace.createOrSelectStack(stackArgs);
    console.info("successfully initialized stack");

    console.info("setting up config...");
    await stack.setConfig("aws:region", { value: args.region });
    console.info("config set");

    console.info("refreshing stack...");
    await stack.refresh({ onOutput: console.info });
    console.info("refresh complete");

    console.info("updating stack...");
    const updateResult = await stack.up({ onOutput: console.info });
    console.info(`update summary: \n${JSON.stringify(updateResult.summary.resourceChanges, null, 4)}`);

    console.info(`website url: ${updateResult.outputs.websiteUrl.value}`);
}
```

Let's break down what we're doing here. The first step is to create the Pulumi stack using the `stackArgs` we just made. For automation to run we need a [workspace](https://www.pulumi.com/docs/using-pulumi/automation-api/concepts-terminology/#workspace) locally. Luckily, the Automation API makes that very simple. The [`auto.LocalWorkspace.createOrSelectStack`](https://www.pulumi.com/docs/reference/pkg/nodejs/pulumi/pulumi/x/automation/#LocalWorkspace-createOrSelectStack) method will create a new local workspace in a temp directory, and either create a new stack or use an existing one with that name. 

Next, we need to configure the stack using [`stack.setConfig`](https://www.pulumi.com/docs/reference/pkg/nodejs/pulumi/pulumi/x/automation/#Stack-setConfig). In our case here, we just need to set the AWS region we want to deploy do, which was passed to us earlier via the `args` property (which the user originally configured in the `_config.yml`).

The next step is to *refresh* the stack. This is the same Pulumi [`refresh`](https://www.pulumi.com/docs/cli/commands/pulumi_refresh/#pulumi-refresh) action that you will be familiar with from the [Pulumi CLI](https://www.pulumi.com/docs/cli/). It compares the new stack definiton against the existing one and determines what will need to change during the update.

Finally, the main event: [`stack.up`](https://www.pulumi.com/docs/reference/pkg/nodejs/pulumi/pulumi/x/automation/#Stack-up). This is where the Automation API actually deploys the stack, creating the S3 bucket, setting permissions, and uploading all the website's files to S3 Bucket Objects. This is the same familiar [`pulumi up`](https://www.pulumi.com/docs/cli/commands/pulumi_up/) action from the commandline. 

Finally, we print out a summary of what Pulumi did, and return the resulting URL so the user can view the website.

## The completed plugin code

Here's the completed code for [`lib/deployer.js`](https://github.com/thoward/hexo-deployer-pulumi/blob/main/lib/deployer.js) all together in its final form:
```js
const fs = require('fs')
const mime = require('mime-types'); 
const path = require("path");
const pulumi = require("@pulumi/pulumi");
const auto = require("@pulumi/pulumi/automation");
const aws = require("@pulumi/aws");

module.exports = async function(args) {

    // handle args from _config.yml
    if (!args.hasOwnProperty('bucket')) {
        args.bucket = 'hexo-website';
    }

    if (!args.hasOwnProperty('region')) {
        args.region = 'us-east-1';
    }

    if (!args.hasOwnProperty('stack')) {
        args.stack = 'public';
    }

    if (!args.hasOwnProperty('project')) {
        args.project = 'hexo-website';
    }

    const contentDir = this.public_dir;

    // Define our stack
    const stackArgs = {
        stackName: args.stack,
        projectName: args.project,
        program: async () => {

            // set up the bucket and necessary permissions
            const bucket = new aws.s3.Bucket(args.bucket, {
                website: {
                    indexDocument: "index.html",
                },
            });

            const ownershipControls = new aws.s3.BucketOwnershipControls("ownership-controls", {
                bucket: bucket.id,
                rule: {
                    objectOwnership: "ObjectWriter"
                }
            });

            const publicAccessBlock = new aws.s3.BucketPublicAccessBlock("public-access-block", {
                bucket: bucket.id,
                blockPublicAcls: false,
            });

            // iterate over website files, creating bucket objects for them
            fs.readdirSync(contentDir, {withFileTypes: true, recursive: true}).forEach(file => {
                const fullPath = path.join(file.path, file.name);
                const relPath = path.join(path.relative(contentDir, file.path), file.name);
                const mimeType = mime.lookup(fullPath);
                if (file.isFile()) {
                    // create bucket object from file
                    const bucketObject = new aws.s3.BucketObject(relPath, {
                        bucket: bucket.id,
                        source: new pulumi.asset.FileAsset(fullPath),
                        contentType: mimeType,
                        acl: "public-read",
                    }, { dependsOn: publicAccessBlock });
                }
            })

            const bucketEndpoint = pulumi.interpolate`http://${bucket.websiteEndpoint}`;
            return {
                websiteUrl: bucketEndpoint
            }
        }
    };

    // create (or select if one already exists) a stack that uses our inline program
    console.info("initializing stack...");
    const stack = await auto.LocalWorkspace.createOrSelectStack(stackArgs);
    console.info("successfully initialized stack");

    console.info("setting up config...");
    await stack.setConfig("aws:region", { value: args.region });
    console.info("config set");

    console.info("refreshing stack...");
    await stack.refresh({ onOutput: console.info });
    console.info("refresh complete");

    console.info("updating stack...");
    const updateResult = await stack.up({ onOutput: console.info });
    console.info(`update summary: \n${JSON.stringify(updateResult.summary.resourceChanges, null, 4)}`);

    console.info(`website url: ${updateResult.outputs.websiteUrl.value}`);
};
```

## Using the plugin

For the last step of this process, we need to install the plugin into our Hexo project. If you were to publish this to NPM as a module, that would be as simple as running `npm install hexo-deployer-pulumi` to add it to the project. However, if you've been following along at home, you can test this out without publishing it by moving the module code we just created into the `node_modules` subfolder in your Hexo project, and adding the dependency into the `package.json`, like any other Node module.

This package *is* [available on NPM](https://www.npmjs.com/package/hexo-deployer-pulumi) so feel free to use the completed demo version from there, or use your local one, whichever you prefer. 

Either way, once that module is installed, we should now be able to deploy to S3 with a simple Hexo command:
```sh
$ hexo deploy
```

If all is working as expected you will now see some very familiar output that looks like you just ran [`pulumi up`](https://www.pulumi.com/docs/cli/commands/pulumi_up/), and most importantly, you will have an auto-generated URL public version of your website hosted on Amazon S3. You can also go into the Pulumi web console and see your auto-generated project and stack there, like any other manually deployed stack.

## Wrapping up

In this article, we've explored how you can use the [Pulumi Automation API](https://www.pulumi.com/docs/using-pulumi/automation-api/getting-started-automation-api/) to build a simple deployment plugin for the static site generator, [Hexo]. By combining Pulumi's infrastructure-as-code capabilities with AWS services like S3, you can easily automate the deployment of websites, and any other data or code you might want to host in the cloud.

Remember that this is a basic example, and a production-grade website deployment system would require more advanced configurations and additional components. For example, you might want to configure [Amazon Cloudfront](https://aws.amazon.com/cloudfront/) as a [CDN](https://en.wikipedia.org/wiki/Content_delivery_network) in front of S3, or use [Route 53](https://aws.amazon.com/route53/) to map a custom domain to your website. You could even create a [blue/green deploy system using Lambda@Edge](https://dev.to/jimmydqv/cloudfront-deployments-with-lambda-edge-4jmh) to ensure reliable zero-latency updates on a critical web property. With the Pulumi Automation API you could easily expand this deployment plugin to do all of that and more.

[hexo]: https://hexo.io/
[pulumi]: https://www.pulumi.com/