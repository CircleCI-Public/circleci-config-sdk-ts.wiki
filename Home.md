# What Is The CircleCI Config SDK?
The CircleCI Config SDK is a JavaScript package library for generating CircleCI config YAML. Use the SDK to replace writing YAML in your projects, enhance [CircleCI's Dynamic Configuration](https://circleci.com/docs/2.0/dynamic-config/), or build integrations with CLI tools or browser-based experiences.

# Get Started
* [Install and setup](./Quick_Start)
* [Usage](./Usage)
* [SDK API Docs](https://furry-adventure-3f2b45c4.pages.github.io/modules.html)
* [Contributing](https://github.com/CircleCI-Public/circleci-config-sdk-ts/blob/main/CONTRIBUTING.md)

## Installation

Using npm:

```shell
$ npm i @circleci/circleci-config-sdk
```

Using yarn:

```shell
$ yarn add @circleci/circleci-config-sdk
```

### Usage

In Node.js:

```typescript
import CircleCI from '@circleci/circleci-config-sdk';
```

In Browser:

```javascript
var CircleCI = require('@circleci/circleci-config-sdk');
```