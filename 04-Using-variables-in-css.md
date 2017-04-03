## 01.
We use [postCSS](http://postcss.org/) for our CSS compiling. This means we can use a lot more functions than normal CSS allows us. In this `lsv-interactive` boilerplate we've can use all the 'tokens' and components from our [lsv-components](https://la-silla-vacia.github.io/lsv-components/) package.

## 02.
On [this page](https://la-silla-vacia.github.io/lsv-components/docs/tokens) you can see all available tokens. You can get them in your CSS in this way:
```css
.myDiv {
  font-family: map(fonts, family-sans);
  background-color: map(colors, primary, base);
}
```

Above example will create:
```css
.myDiv {
  font-family: 'Roboto', sans-serif;
  background-color: #44a5db;
}
```