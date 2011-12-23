Bar charts are very similar to line charts. By default bar charts are vertical and grouped.

To use pie charts include these two namespaces:

    #PHP
    use GoogleChartGenerator\Chart\BarChart\BarChart;
    use GoogleChartGenerator\Chart\BarChart\Bar;

##Bar chart

In this short example we'll make bar chart with 5 bars.

    #PHP
    $chart = new BarChart();
    $chart->addData(new Bar(array(20,30,60,40,10)));

![Bar chart default settings](http://chart.googleapis.com/chart?cht=bvg&chs=300x200&chd=t:20,30,60,40,10&chtt=Default+settings&chco=ffa909&chxt=x,y&chxr=0,0,4|1,0,60&chg=0,33.3,3,3 "Bar chart default settings")

When passing more bar collections to the same chart, bars will be automatically grouped by x values:

![More bars in the same chart](http://chart.googleapis.com/chart?cht=bvg&chs=620x200&chd=t:89,72,45,11,34,100|97,17,52,53,91,58|26,32,89,0,90,85&chtt=More+bars+in+the+same+chart&chco=ffa909,26348c,4fc400&chdl=Bar+%231|Bar+%232|Bar+%233&chxt=x,y&chxr=0,0,5|1,0,98&chg=0,33.3,3,3 "More bars in the same chart")

Eventually, if you prefer stacked bar chart you can set it in the chart constructor.

    #PHP
    $chart = new BarChart(array('stacked' => true));
    $chart->addData(new Bar(array(22,1,53,6,15,15)));
    $chart->addData(new Bar(array(40,40,47,14,41,22)));

Image output for these two data collections is:

!["Stacked bar chart"](http://chart.googleapis.com/chart?cht=bvs&chs=300x200&chd=t:22,1,53,6,15,15|40,40,47,14,41,22&chtt=Stacked+bar+chart&chco=ffa909,26348c&chxt=x,y&chxr=0,0,5|1,0,162&chg=0,33.3,3,3 "Stacked bar chart")

####Horizontal Bar Chart

By default bar charts are vertical, but you can switch to horizontal chart by using `setPosition('horizontal')` or setting it right in the class constructor.

    #PHP
    $chart = new BarChart(array('position' => 'horizontal'));
    // or
    $chart->setPosition('horizontal');

Horizontal charts support both grouped and stacked charts.

!["Grouped horizontal chart"](http://chart.googleapis.com/chart?cht=bhg&chs=300x210&chd=t:90,23,100|64,51,75&chtt=Grouped+horizontal+chart&chco=ffa909,26348c&chxt=y,x&chxr=0,0,2|1,0,88&chg=25,0,3,3 "Grouped horizontal chart")

!["Stacked horizontal chart"](http://chart.googleapis.com/chart?cht=bhs&chs=300x210&chd=t:44,10,37,25,24,35|10,33,24,25,32,17|6,33,40,27,36,41&chtt=Stacked+horizontal+chart&chco=ffa909,26348c,4fc400&chxt=y,x&chxr=0,0,5|1,0,221&chg=25,0,3,3 "")

#####List of Useful Public Methods

`void setPosition(string $position)` - set chart orientation (horizontal, vertical)  
`string getPosition()` - get chart orientation  
`boolean isVertical()` - returns true when chart's orientation is vertical, otherwise false  
`boolean isHorizontal()` - returns true when chart's orientation is horizontal, otherwise false  
`void setStacked(boolean $stacked)` - set chart to be stacked  
`boolean isStacked()` - returns true when chart to be stacked, otherwise false  
