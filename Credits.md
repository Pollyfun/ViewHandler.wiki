The original version of ViewHandler was developed by me for internal use at [PSK Syd](http://psksyd.com/) in 2015-2016. The grid is still used there in various places of the web systems to present Domino data in a grid.

In 2016, PSK Syd decided to upgrade the frontend of the systems to a ReactJS solution, making ViewHandler obsolete. Since then I've continually developed this project in my personal time and have created this open source version so it can be used by other companies and individuals.

Most of the codebase has been rewritten, and some features I've added includes:

* A new API for configuration of grids and columns.
* An SQL database do store data in the browser.
* Virtual rendering.
* An interface-layer to allow any backend that produces json data.
* Unit tests with QUnit.

I can be reached at illuvatargames@gmail.com.

