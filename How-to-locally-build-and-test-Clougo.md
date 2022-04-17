## Before you start
* Install [NodeJS](https://nodejs.org/).
* Install http-server module:
```
npm install -g http-server
```
* Install eslint module:
```
npm install -g eslint
```
* (optional) Install [VSCode](https://code.visualstudio.com/) (or your favorite IDE).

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
* Manual deployment

https://docs.microsoft.com/en-us/azure/app-service/quickstart-html

Example:
```
az webapp up --location centralus --name clougo1 --html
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
