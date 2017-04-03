## 01. 
We have a [library](https://la-silla-vacia.github.io/lsv-components/) with a lot of ready made components we can use. 

## 02.
For example our [toggle](https://la-silla-vacia.github.io/lsv-components/components/detail/toggle) component. Our default page looks like this:
```jsx
import { h, render, Component } from 'preact';
import s from './styles.css';

const Base = () => (
  <div className={s.container}>
    Hello world
  </div>
);

export default Base;
```

And if we want to use our Toggle component it will look like this:
```jsx
import { h, render, Component } from 'preact';
import { Toggle } from 'lsv-components';
import s from './styles.css';

const Base = () => (
  <div className={s.container}>
    Hello world
    <Toggle title="This is the toggle title">
      This the toggle content
    </Toggle>
  </div>
);

export default Base;
```

As you can see we imported the `Toggle` on line 2 from our `lsv-components` package. On line 8 we want to show it in our HTML with a custom prop type `title` and the content inside the toggle.