## Before you start
* Install [NodeJS](https://nodejs.org/).
* Install http-server.
* (optional) Install VSCode (or your favorite IDE).
```
npm install -g http-server
```
* Install eslint
```
npm install -g eslint
```

## Building and Testing
* Clone the repo (one time)
```
git clone https://github.com/clougo-proj/Clougo
cd Clougo
```
* Build
```
npm run build
```
* Test
```
npm run test
```
* Start a local web server
```
npm run server
```

## Testing Clougo
* Test Clougo CLI
```
Clougo>cd logo
Clougo/logo>node logo
Welcome to Logo
?
```
* Run all tests
```
Clougo/logo>node logo --test
```

* Run a specific test
```
Clougo/logo>node logo --test <test_path>
```
For example:
```
Clougo/logo>node logo --test comb.pi10
Clougo/logo>node logo --test comb
Clougo/logo>node logo --test pi10
```

* Run a logo source file
```
Clougo/logo>node logo ..\unittests\comb\pi10.lgo
```
