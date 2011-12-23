In this tutorial I'll show you step by step how to make a chart like this one:

![GoogleChartGenerator tutorial](http://chart.googleapis.com/chart?cht=lxy&chs=800x200&chd=t:-1|78,54,89,16,41,18,0,29,43,92,73,100,92,29,18,30,55,69,38,67|-1|62,49,48,62,55,43,49,59,47,65,59,65,65,52,49,55,51,65,52,43|5,6,7,8,9,10,15,16,17|56,34,39,66,57,26,63,31,5&chtt=GoogleChartGenerator+tutorial&chdl=Line+%231|Line+%232|Line+%233&chxt=x,y&chco=ffa909,8c579d,26348c&chxr=0,0,19|1,0,100&chg=12.5,33.3,3,3&chls=1|3|1&chds=0,19,0,100,0,19,0,100,0,19,0,100 "GoogleChartGenerator tutorial")

and demonstrate basic principles that are the same for all kinds of charts.   
For better understanding of class inheritance you can check Developement section or for detailed descriptions of particular chart type see:

 - [Line chart](http://www.martinsikora.com/googlechartgenerator-line-chart "Line chart")
 - [Pie chart](http://www.martinsikora.com/googlechartgenerator-pie-chart "Pie chart")
 - [Bar chart](http://www.martinsikora.com/googlechartgenerator-bar-chart "Bar chart")

###Defining a Chart

Lets begin with creating an instance of `LineChart` class:

    #PHP
    use GoogleChartGenerator\Library\LineChart\LineChart;
    use GoogleChartGenerator\Library\LineChart\Line;

    $chart = new LineChart();

change it's size and title

    #PHP
    $chart->setSize('800x200');
    $chart->setTitle('GoogleChartBundle tutorial');
    $chart->setLegend(true);

alternatively you can set chart size and title in the chart constructor:

    #PHP
    $chart = new LineChart(array('title' => 'GoogleChartGenerator tutorial', 'size' => '800x200', 'legend' => true));

Every chart has these three options (size, title and legend) and every option has it's setter and getter method (for complete list of all public methods see the list bottom).

#####Size

By default, size is set to `300x200`. To specify chart's size use format `%WIDTH%x%HEIGHT%` (for instance `300x150`) or `%SIDE_LENGHT%` (like `500`, this will result in a chart `500x500`).

To set/get chart's size use `setSize($size)` or `getSize()` methods.

#####Legend

Legend is disabled by default but you can enable or disable it by calling `setLegend($position)` method and setting it to `l`, `r`, `b`, `t`. It means left, right, bottom and top respectively. When you just set legend to `true` it will be automatically rendered at the default position (on the right side). To disable legend simply set it to `false` or `null`.

To set/get chart's legend position use `setLegend($position)` or `getLegend()` methods.

#####Title

Default title for every chart is `Chart #chart_number`. You can hide title by setting it to `false`.

To set/get chart's title use `setTitle($title)` or `getTitle()` methods.

###Adding Lines

Now we can add some values:

    #PHP
    $chart->addLine(new Line(array(78,54,89,16,41,18,0,29,43,92,73,100,92,29,18,30,55,69,38,67)));
    
Line object represents a single line. By passing an array to its contructor we set some y values. LineChart will automatically set array keys as x values (in this case numbers 0 - 19). LineCharts and Lines are deeper described in a special article.

**Note**: Every data collection like Line object inherins `AbstractChartData` class that allows you to manipulate with collection's data in the same way as it was just an ordinary array.

    #PHP
    $line = new Line(array(73,50,83,15,38,17,0,27);)
    foreach ($line as $x => $y) {
        // ...
    }
    
    // access any value directly
    echo $line[3]; // prints 15

    // or count values
    echo count($line) // prints 8
    
So lets add another line to our chart and change its color and width:

    #PHP
    $line = new Line(array(58,46,45,58,51,40,46,55,44,60,55,60,60,48,46,51,47,60,48));
    $line->add(40); // adds a value to the end
    // format RRGGBB
    $line->setColor('8c579d');
    // make line bolder
    $line->setWidth(3);
    // add it to the chart
    $chart->addLine($line);

There's also alternative way of setting these options right in the class constructor.

    #PHP
    $line = new Line(array(58,46,45,58,51,40,46,55,44,60,55,60,60,48,46,51,47,60,48,40),
                     array('color' => '8c579d', 'width' => 3));

Finally add the last line (the blue one):

    #PHP
    $chart->addLine(new Line(array(5=>52, 6=>32, 7=>36, 8=>61, 9=>53, 10=>24, 15=>59, 16=>29, 17=>5)));

All charts have some predefined colors therefor we don't need to specify color for every single line.

Here's complete source code for this chart in just four lines:

    #PHP
    $chart = new LineChart(array('title' => 'GoogleChartBundle tutorial', 'size' => '800x200'));
    $chart->addLine(new Line(array(73,50,83,15,38,17,0,27,92,86,68,83,93,27,17,28,51,64,35,62)));
    $chart->addLine(new Line(array(58,46,45,58,51,40,46,55,44,60,55,60,60,48,46,51,47,60,48,40), array('color' => '8c579d', 'width' => 3)));
    $chart->addLine(new Line(array(5=>52, 6=>32, 7=>36, 8=>61, 9=>53, 10=>24, 15=>59, 16=>29, 17=>5)));

###Rendering

The simplest way to render a chart is calling `render` method that generates an `<img>` tag with href, alt, title, width and height attributes.

In PHP:

    #PHP
    echo $chart->render();

These both methods output:

    #HTML
    <img src="http://chart.googleapis.com/chart?cht=lxy&chs=800x200&chd=t:-1|78,54,89,16,41,18,0,29,99,92,73,89,100,29,18,30,55,69,38,67|-1|62,49,48,62,55,43,49,59,47,65,59,65,65,52,49,55,51,65,52,43|5,6,7,8,9,10,15,16,17|56,34,39,66,57,26,63,31,5&chtt=GoogleChartBundle+tutorial&chxt=x,y&chco=ffa909,8c579d,26348c&chg=12.5,33.3,3,3&chls=1|3|1&chds=0,19,0,100,0,19,0,100,0,19,0,100" alt="GoogleChartBundle tutorial" title="GoogleChartBundle tutorial" width="800" height="200" />

Eventually you can get just chart's URL by calling:

    #PHP
    echo $chart->renderUrl();

For debugging purposes you might find interesting method `debugUrl`. This method returns the same URL as `renderUrl` but it adds line breaks and some indentation for better readability:

    #HTML
    http://chart.googleapis.com/chart
        ?cht=lxy
        &chs=800x200
        &chd=t:-1|78,54,89,16,41,18,0,29,99,92,73,89,100,29,18,30,55,69,38,67|-1|62,49,48,62,55,43,49,59,47,65,59,65,65,52,49,55,51,65,52,43|5,6,7,8,9,10,15,16,17|56,34,39,66,57,26,63,31,5
        &chtt=GoogleChartBundle+tutorial
        &chxt=x,y
        &chxr=0,0,19|1,0,93
        &chco=ffa909,8c579d,26348c
        &chg=12.5,33.3,3,3
        &chls=1|3|1
        &chds=0,19,0,100,0,19,0,100,0,19,0,100

###Axis and Grids

Axis and grids are not common for all types of charts, that's why they're not covered in this tutorial. For more information see [Axis and Grids tutorial](http://www.martinsikora.com/googlechartgenerator-axis-and-grids "Axis and Grids tutorial").
