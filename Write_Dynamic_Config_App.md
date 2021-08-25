# How To Write A Dynamic Config App (JavaScript)

Build a simple JavaScript Dynamic Config App. This app will make use of [CircleCI's Dynamic Config](https://circleci.com/docs/2.0/dynamic-config/) to build a CircleCI Config YAML at run-time.

See the [full source for this example.](https://github.com/CircleCI-Public/circleci-config-sdk-ts/tree/main/sample/01-dynamic-workflow-javascript)

## Initialize `.circleci`
In your git repository, in the root directory ensure there is a `.circleci/` directory.

Then add a `config.yml` file and a `dynamic` (or any name) directory.

```
└── .circleci/
    ├── dynamic/
    └── config.yml
```

Our `dynamic` directory will contain our actual config application source.
The `config.yml` file will use [CircleCI's Dynamic Config](https://circleci.com/docs/2.0/dynamic-config/) to build our config file in the `dynamic` directory and execute it.

## Setup `config.yml`

Copy and paste the following YAML into `config.yml`

```yaml

version: 2.1
orbs:
  # Continuation orb makes it easy to send
  # the generated config to the continuation API.
  continuation: circleci/continuation@0.2.0
  # Node orb used to build our config app in a Node environment.
  node: circleci/node@4.7.0
setup: true
jobs:
  generate-config:
    executor: node/default
    steps:
      - checkout
      # Cache our app
      - node/install-packages:
          app-dir: .circleci/dynamic
      # Generate config. Our `app.js` will write
      # `dynamicConfig.yml` to a file.
      - run:
          name: Generate config
          command: |
            node .circleci/dynamic/app.js
      # Pass the generated dynamic config to the
      # Continuation orb to trigger the Pipeline.
      - continuation/continue:
          configuration_path: ./dynamicConfig.yml
workflows:
  dynamic-workflow:
    jobs:
      - generate-config
```

This will run our config application in `dynamic/` and execute it on every push. We are defining a dynamic workflow by providing the `setup: true` key-value pair. This is a special key that will allow us to take advantage of Dynamic Config.

## Write The Config App

The CircleCI Config SDK is a library that can be used in any Node/JavaScript application. The goal of the "config app" will be to generate a new CircleCI config YAML file and write it to disk.

This allows you to use JavaScript to implement logic to modify how we generate our config file using external inputs, such as run-time environment variables, HTTP calls, git data, etc.

Specifically in our example config app, we will accomplish the following:
* Create one reusable Docker _executor_ (NodeJS) module
* Create two _job_ modules
  * Each job will use the reusable executor
* Conditionally add `jobB` to the _workflow_ using an _if_ statement in JavaScript

### Setup Node Project

1. `cd` into the `./circleci/dynamic` directory as this will hold all of our config app's source code.

2. Run `npm init` or `yarn init` to initiate the app and create a `package.json` file.
  a. Once entered, a prompt will appear asking a series of questions. Enter any values you prefer or leave the defaults except for `main`, ensure this property has the value `app.js`

3. Install the CircleCI Config SDK.
  a.

### Create Config Component Directories

In this example, each _job_ and _executor_ will be exported as separate modules so they could more easily be re-used the future.

Inside `./circleci/dynamic`, create two directories: `executors` and `jobs`.

```
└── .circleci/
    ├── config.yml
    └── dynamic/
        ├── executors/
        ├── jobs/
        └── package.json
```

### Populate JS Files

1. Add to the `dynamic/` directory a new `app.js` file
2. Add to `dynamic/executors/` a `docker-node.js` file
3. Add to `dynamic/jobs/` two files:
  a. `jobA.js`
  b. `jobB.js`

```
└── .circleci/
    ├── config.yml
    └── dynamic/
        ├── executors/
        │   └── docker-node.js
        ├── jobs/
        │   ├── jobA.js
        │   └── jobB.js
        ├── app.js
        └── package.json
```

### Writing The App.js File

The main application which will generate the final CircleCI Config YAML file.

Begin by importing the CircleCI Config SDK

```javascript
const CircleCI = require("@circleci/circleci-config-sdk");
```

Import config components, these will be created in a few steps.

```javascript
// Import Config Components
const dockerNode = require("./executors/docker-node");
const jobA = require("./jobs/jobA");
const jobB = require("./jobs/jobB");
```

Initialize a new CircleCI Config.

```javascript
// Initiate a new Config
const myConfig = new CircleCI.Config()
```

Add all config elements to the config object.

```javascript
// Add elements to the config
myConfig.addExecutor(dockerNode)
  .addJob(jobA)
  .addJob(jobB)
```

Begin to construct a _Workflow_. The workflow orchestrates how our pipeline will run when executed on CircleCI.

```javascript
// Instantiate new Workflow
const dynamicWorkflow = new CircleCI.Workflow("dynamic-workflow");
```

Add `jobA` to the newly created `dynamic-workflow` _workflow_

```javascript
dynamicWorkflow.addJob(jobA);
```

For the sake of example, we will conditionally add `jobB` using a native `if` in JavaScript. This is to demonstrate that _any_ programming logic could be used to modify how your config is built.

```javascript
// Conditionally add jobB
if (1 == 1) {
  dynamicWorkflow.addJob(jobB);
}
```

Add the _Workflow_ to the config object.

```javascript
// Add the dynamic workflow to the config
myConfig.addWorkflow(dynamicWorkflow);
```

Stringify the config, this generates the output YAML.

```javascript
// New Config file
const MyNewConfigYAML = myConfig.stringify();
```

Finally, write the generated config to a file.
To do this, we will need to import the node `fs` package. Add the following line to the top of your `app.js`

```javascript
const fs = require('fs');
```

And finally at the bottom of the `app.js` file, write the config to a file. In this example, the file is named `dynamicConfig.yml`.

```javascript
fs.writeFile('./dynamicConfig.yml', MyNewConfigYAML, (err) => {
  if (err) {
    console.log(err);
    return
  }
})
```

#### Writing An Executor

Open `./circleci/dynamic/executor/docker-node.js`

Here is the full _Executor_ code

```javascript
const CircleCI = require("@circleci/circleci-config-sdk");
const dockerNode = new CircleCI.Executor.DockerExecutor(
  "docker-node",
  "cimg/node:lts"
);
module.exports = dockerNode;
```

#### Writing The Jobs

Open `./circleci/dynamic/jobs/jobA.js`

`jobA` and `jobB` in this example are fundamentally the same but each echos out something different.

Import both the SDK and the previously created executor.

```javascript
const CircleCI = require("@circleci/circleci-config-sdk");
const dockerNode = require("../executors/docker-node");
```

Create the new job with the name "jobA".

```javascript
const jobA = new CircleCI.Job("jobA", dockerNode);
```

All jobs require at least one [step](https://circleci.com/docs/2.0/configuration-reference/?section=configuration#steps). All available steps can be found under `CircleCI.Command`. In this example a [run](https://circleci.com/docs/2.0/configuration-reference/?section=configuration#run) step is used to echo out a message.

```javascript
jobA.addStep(new CircleCI.Command.Run({ command: "echo hello from Job A" }));
```

Finally export the job module

```javascript
module.exports = jobA;
```

Do the same for `jobB`.

## Test it out!
Commit your changes and push your new `./circleci` directory changes.

When your pipeline is triggered, you will see there will be two workflows, one will have a `setup` badge icon. The one with the `setup` badge is our `config.yml` file which built and executed our dynamic config, and the next workflow is the result of our compiled config!

![CircleCI Pipeline Example](./img/dynamic-workflow-example.png)