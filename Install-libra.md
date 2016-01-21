If you want to run _Libra_ locally on your machine, be sure you have the following requirements installed.

###Requirements

- [Git](http://git-scm.com/book/en/Getting-Started-Installing-Git)
- [Node](http://nodejs.org/download/)
- [Bower](http://bower.io/#install-bower)


Clone Libra from the command line:

``` sh
$ git clone https://github.com/CodeForAfrica/AfricanSpending.ComparativeScales.git
```

browse to Libra root folder:

``` sh
$ cd AfricanSpending.ComparativeScales
```

install node dependencies:

``` sh
$ npm install
```

install bower dependencies:

``` sh
$ bower install
```

###Run the app

**development:**

``` sh
$ grunt serve
```

You can now open the app at [http://localhost:9000](http://localhost:9000)

**production:**

``` sh
$ grunt build
```

the app will be available in the ```dist/``` folder

**note:** running ```$ grunt build``` will automatically publish the app on ```gh-pages``` branch and make it available at ```http://[your username].github.io/AfricanSpending.ComparativeScales/```