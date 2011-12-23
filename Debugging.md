###Rendering Process

Chart definition (chart URL) consists of key => value pairs, like `chd=t:-1|46,11,29,22,39,43,20` where `chd` is a key and `t:-1|46,11,29,22,39,43,20` is it's value. By calling `render()` or `renderUrl()` chart collects all these parts from `getUrlParts()` method, connects them together with `&` and adds `https://chart.googleapis.com/chart?` to the beginning. All URL part method names have always format `getXXXUrlPart()`.

Every chart inherits `getUrlParts()` method and adds some chart specific key => value pairs. For example LineChart:

    #PHP
    protected function getUrlParts() {
        return array_merge(
            parent::getUrlParts(),
            array (
                'chls' =>  $this->getLineStylesUrlPart(),
                'chds' =>  $this->getScalesUrlPart(),
            )
        );
    }

###Class Hierarchy

This class diagram illustrates class hierarchy and which url parts each class inherits and adds.

![GoogleChartBundle - class hirearchy](http://www.martinsikora.com/web/uploads/assets/googlechartbundle-class-hierarchy.png "GoogleChartBundle - class hirearchy")

###Examples

<strike>Although, most of all chart methods are covered by unit tests</strike>, sometimes it's helpful to see the visual appearence. GoogleChartGenerator has a couple of example PHP scripts that render various charts to test all functionality.

    examples/linechart.php
    examples/barchart.php
    examples/piechart.php

Each script contains several different charts, each chart with four control links that shows you chart's generated url (formated for better readability), options, data and the chart itself. It's much more comfortable than investigating source code and trying to find out why the chart doesn't look like you were expecting.

###Unit Tests

All unit tests are in the `GoogleChartGenerator\Develop\Test` directory.

For more information on how to run tests see [PHPUnit documentation](http://www.phpunit.de "PHPUnit documentation").

###Change Log

######v0.1.4 - Jun 14th, 2011

 - **transformed into a standalone library**
 - data for line chart and bar chart are encoded by default

######v0.1.3 - Mar 10th, 2011

 - updated for Symfony2 PR7

######v0.1.2 - Feb 26th, 2011

 - added bar charts
 - added pie charts
 - fixed a few minor bugs

######v0.1.1 - Feb 11th, 2011

 - completed documentation
 - added grids, sparkline, legend
 - custom x values
 - fixed many bugs

######v0.1.0 - Jan 28th, 2011

 - first public release
 - only basic line charts
