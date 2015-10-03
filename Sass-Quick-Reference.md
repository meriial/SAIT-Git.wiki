### Official Documentation:

http://sass-lang.com/

http://sass-lang.com/documentation/Sass/Script/Functions.html (function docs)

### Tutorials and Reference

http://sass-lang.com/guide

http://thesassway.com/guides (more advanced articles)

https://scotch.io/tutorials/getting-started-with-sass

### Simple Installation

* Install ruby - http://rubyinstaller.org/
* Make sure that ruby is installed by running `ruby -v`
* run `gem install sass`
* Make sure that sass is installed by running `sass -v`

> If you are using the terminal in SourceTree, you may need to quit and restart SourceTree for the terminal to be able to 'see' these programs.

### Basic Usage:

`sass source.scss destination.css`

### Automatic Compiling

`sass --watch source.scss:destination.css`

or, more conveniently, watch an entire directory

`sass --watch path/to/source_directory:path/to/destination_directory`

### Nested rules

```sass
.parent {
  rule: value;
  .child {
    rule: value;
  }
}
```

### Variables

```sass
$colour: #345;

.parent {
  color: $colour;
}
```

### Imported Files

Where '_otherfile.scss' exists in the same directory as the current file

```sass
@include "otherfile"
```

### Built-in functions

Built-in function documentation: http://sass-lang.com/documentation/Sass/Script/Functions.html

```sass
.parent {
  color: lighten(red, 10%);
}
```