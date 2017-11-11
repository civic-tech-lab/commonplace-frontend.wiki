This section documents tools we have adopted for use in `commonplace-frontend` development.

Each tools contains a brief description, motivation and, where relevant, a link to a wiki article with further documentation.

## Prettier

Prettier is an opinionated, automatic code-formatting tool.

### Motivation

Inspired by tools like [`elm-format`](https://github.com/avh4/elm-format) and [`gofmt`](https://blog.golang.org/go-fmt-your-code), Prettier complements code-linting tooling with an opinionated, automatic style formatter.  Using an opinionated tool like Prettier allows us to spend less time debating code style and more time solving interesting problems.

## [[Flow]]

Flow is a static type-inference tool for JavaScript.

### Motivation

We believe that once a project or team becomes large enough that not every programmer can hold the whole codebase in their head, additional documentation becomes extremely valuable.

Static typing tools provide a scheme for formally documenting and statically analyzing the contract of each piece of code.  Well-defined interfaces provide better guarantees, and reduce the burden of knowledge on individual developers.

## [[React Storybook]]

React Storybook is a development sandbox and component catalog for React.

### Motivation

React Storybook is intended to provide an environment where developers can quickly scaffold components in isolation, before incorporating them into the main project.  It is also useful as an inventory of available components, which developers can review at any time.