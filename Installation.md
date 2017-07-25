A Visual Studio solution is included. It's named VS.sln and is in the ViewHandler main folder. It contains two projects.
* ViewHandler
* ViewHandlerTester. Contains unit tests.

When creating a page that uses ViewHandler, the page needs to include a reference to one of the interface files located in ViewHandler\Scripts\Interface. Either local.js, domino.js or a custom one. The interface file in its turn uses the api.js file to communicate with and control the ViewHandler instance.

See [Hello world](https://github.com/Pollyfun/ViewHandler/wiki/Hello-world) for example code.