# How To Write A Static Config App (JavaScript) [IN PROGRESS]
When writing a static config file using the CircleCI Config SDK, it is possible to write your config app and compile the config file locally with the help of git pre-hooks. No YAML is required.

Familiarize yourself with the process of generating a dynamic config, as much of the process is the same.

[How to write a dynamic config app](./Write_Dynamic_Config_App)

When writing a static config app, no original `config.yml` is needed, as it will be generated at the time the commit message is created.

Begin with a similar structure shown in the dynamic config example, without the `config.yml`. In this example, the source directory has also been renamed to `static/`

```
└── .circleci/
    └── static/
        ├── executors/
        │   └── docker-node.js
        ├── jobs/
        │   ├── jobA.js
        │   └── jobB.js
        ├── app.js
        └── package.json
```

The main difference between this application and the dynamic application is where and when the config is generated. In a "dynamic" config app, the config is generated "just-in-time" in the CircleCI platform. Using this static method, the config will be generated locally on our machine with the help of a tool called [husky](https://typicode.github.io/husky/#/)

## Setup Source
cd into the source directory `cd .circleci/static/` to modify our static config app.

Ensure the Config SDK has been installed following the dynamic config steps.

## Setup Husky

-- Coming soon