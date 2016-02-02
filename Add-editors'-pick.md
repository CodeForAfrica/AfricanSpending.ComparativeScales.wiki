to add an editors' pick your have to follow these 3 steps:

1. modify the editors' pick ```data.json``` file
2. add the icon to ```icon/``` folder
3. re-build the project

### add description

browse to editors' pick folder:

``` sh
$ cd app/data/editorpicks/
```

open ```data.json``` file with your favorite editor.

copy/paste one element and fill with the new information

```json
  {
    "objDescription": "Teacher’s monthly salary in Kenya",
    "source": "http://thesource.com",
    "credits": "Created by Joe Doe from the Noun Project",
    "objvalue": 300,
    "costDate": "2016/02/27",
    "iconUrl": "data/editorpicks/icons/icon3.svg"
  }
```

| property|value|
| ------------- |-------------|
|objDescription|description of the comparison. Max 100 characters|
|source|the source of the comparison value. Max 100 characters|
|credits|credits of the icon used|
|objvalue|the cost in USD of 1 item|
|costDate|when the cost was checked/converted from other currencies|
|iconUrl|add the name of the icon to the icon folder|

### add icon

browse to editors' pick icons folder:

``` sh
$ cd app/data/editorpicks/icons/
```

and add here the icon. 
Follow the [guidelines](https://thenounproject.com/handbook/create/#technical_guidelines) for creating the icon.

### re-build the project

browse to Libra root folder:

``` sh
$ cd AfricanSpending.ComparativeScales
```

re-build the app

``` sh
$ grunt build
```

see [here](http://codeforafrica.github.io/AfricanSpending.ComparativeScales) the result!