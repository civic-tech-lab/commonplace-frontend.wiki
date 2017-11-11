# React Storybook

This project uses [React Storybook](https://storybook.js.org/) for development.  React Storybook provides a sandbox environment for building and testing components independently.  It also serves as a useful inventory of existing components.

## Running Storybook

Storybook can be launched in watch mode with the following command:

```bash
$ yarn storybook
```

## Adding new stories

There are two steps to creating a new story.

1. Create a file named `demo.js` in the folder alongside the component you wish to demo.
2. Import this file in `.storybook/config.js`

Inside the new demo file you have created, import `storiesOf` from `@storybook/storybook`.
A basic story will look something like this.

```javascript
// @flow
import React from 'react';
import { storiesOf } from '@storybook/react';

import MyComponent from './MyComponent';

storiesOf('MyComponent', module)
  .add('default', () => <MyComponent />)
  .add('with configuration A', () => <MyComponent config="A" />);
```

Note that you can add demos for multiple configurations of your component.  This lets you quickly review how changes will affect your component while in different states.

For more information, see [Writing Stories](https://storybook.js.org/basics/writing-stories/) from the official documentation.