## 01.
Open your project with your favorite editor, for example InteliJ or Atom

## 02.
Inside the `src` directory you find `base.js` and `base.css`. These are the entry files.

## 03.
We use Preact, a lightweight React alternative and CSS Modules. So if you want to give an element a class, you have to use `className={s.myClassName}` instead of `class="myClassName"`. All classes will be hashed automatically to prevent duplicates and/or unwanted conflicts with the parent site.

## 04.
Inside the `render()` function you can write all the HTML you like.