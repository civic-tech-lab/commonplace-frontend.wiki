This project uses [Flow](https://flow.org/), a static type analysis tool, to help catch more bugs during development and before they reach runtime.

## Writing type annotations

Flow will attempt to infer types as much as possible.  However, for performance reasons, type annotations are required at module boundaries.

Flow type annotation syntax uses a colon followed by a type descriptor after any expression, assignment or declaration.

e.g.
```javascript
const x: string = 'my string';
```

Flow type annotations are stripped by a Babel transformation at compile time, and have no effect on the runtime behaviour of your code.

For a full syntax definition, see the [official documentation](https://flow.org/en/docs/types/).

SaltyCrane Blog maintains an excellent [Cheat Sheet](https://www.saltycrane.com/flow-type-cheat-sheet/latest/) documenting the built-in types supported by Flow.

## Usage

### Continuous Integration

Flow is run on our Circle CI service whenever a PR is opened.  Errors will be reported to Github, and hopefully resolved before they reach master.

### Command line usage

Flow can also be run from the command line.  The simplest way to do this is with the command `yarn flow`.  For more options, see the [Flow command line documentation](https://flow.org/en/docs/cli/).

### IDE integrations

For anyone intending to contribute substantially to this codebase, it is recommended to use an IDE with Flow integration support.  Integrations will allow you to see Flow errors as you type, in real time.

At time of writing, the editors with the best support are probably:

* Atom (via [Nuclide](https://nuclide.io/), Facebook's official IDE environment)
* VS Code (via the [Flow Language Support](https://marketplace.visualstudio.com/items?itemName=flowtype.flow-for-vscode) extension)

Additional supported editors: https://flow.org/en/docs/editors/

## Configuration

Flow has project level configuration options.  These are defined in our project in [`.flowconfig`](https://github.com/civic-tech-lab/commonplace-frontend/blob/master/.flowconfig).

Flow configuration is documented [here](https://flow.org/en/docs/config/).

## Type Definition Files

By default, Flow will infer the type of third-party modules as `any`.  To improve on this, developers can optionally provide a type definition file describing the API of these modules.

We keep flow type definition files in two places:

* `/flow/libs` — Custom type definition files authored by Commonplace team members.
* `/flow-typed` — Type definition files sourced from [`flow-typed`](#flow-typed)

### Flow-typed

[Flow-typed](https://github.com/flowtype/flow-typed) is a community project collecting and maintaining third-party type definition files for popular projects.

Flow-typed provides a CLI tool which can be used to install and upgrade typedefs for use in this project.

Install the flow-typed CLI with:

```
$ yarn global add flow-typed
```

Basic usage looks like the following:

```
$ flow-typed install package@1.x
```

The full documentation and list of typedefs available can be reviewed in the project [repository](https://github.com/flowtype/flow-typed).