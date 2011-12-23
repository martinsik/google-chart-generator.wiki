###Axis

Supported by: [Line charts](http://www.martinsikora.com/googlechartgenerator-line-chart "Line charts"), [Bar charts](http://www.martinsikora.com/googlechartgenerator-bar-chart "Bar charts")

Every chart that inherits class `AbstractAxisChart` has X and Y axis. Both axis are automatically created in a chart's constructor. By default Y axis is set to the maximum value in all data collections, minimum is 0. X axis both minimum and maximum are automatic.

![Default settings](http://chart.googleapis.com/chart?cht=lxy&chs=200x150&chd=t:-1|83,100,61,90,61,13,82,54,76,10,33,92,80,57,79,20,86,62,77,77&chtt=Default+settings&chxt=x,y&chxr=0,0,19|1,0,84&chco=ffa909&chg=33.33,33.33,3,3 "Default settings")

    #PHP
    // These functions return the first 'x' axis or the first 'y', respectively.
    $chart->getXAxis();
    $chart->getYAxis();

    // Axis class supports chaining
    $chart->getYAxis()->setMax(150)->setMin(-50);

You can specify ranges for both axis.

    #PHP
    $chart->addLine(new Line(array(4 => 50, 5 => 30, 7 => 30, 8 => 45, 10 => 20)));
    $chart->getXAxis()->setMin(-2)->setMax(12);
    $chart->getYAxis()->setMin(-20)->setMax(120);

![Custom axis ranges](http://chart.googleapis.com/chart?cht=lxy&chs=300x200&chd=t:4,5,7,8,10|50,36,36,46,29&chtt=Custom+axis+ranges&chxt=x,y&chxr=0,-2,12|1,-20,120&chco=ffa909&chg=25,33.33,3,3&chds=-2,12,0,100 "Custom axis ranges")

Althought, usually you use just two axis, Google Chart API allows you to use more ranges for the same axis. This feature is not implemented yet.

#####List of public methods

`void **setEnabled**(boolean $enabled)` - set whether this axis will be rendered in the chart (default: true).  
`boolean isEnabled()` - get whether this will be rendered in the chart.  
`void setPosition(string $position)` - set axis position of the axis (y = left, x = bottom, r = right, t = top)  
`string getPosition()` - get axis position  
`void setMin(integer $minimum)` - set minimum axis value (default: 0)  
`integer getMin()` - get minimum axis value  
`void setMax(integer $minimum)` - set maximum axis value (default: auto)  
`integer getMax()` - get maximum axis value  
`boolean isVertical()` - returns true if the axis position is `y` or `r`, otherwise false  
`boolean isHorizontal()` - returns true if the axis position is `x` or `t`, otherwise false  

###Grids

Supported by: [Line charts](http://www.martinsikora.com/googlechartgenerator-line-chart "Line charts"), [Bar charts](http://www.martinsikora.com/googlechartgenerator-bar-chart "Bar charts")

Every chart that inherits class `AbstractAxisChart` has a grid. Every chart has always only one grid. By default, grid tries to devide chart into parts by around 100 pixels (depends on the chart size). 

Default chart 300x200:

![Default chart 300x200](http://chart.googleapis.com/chart?cht=lxy&chs=300x200&chd=t:-1|43,15,30,57,48,26,31,82,83,25,18,33,100,90,28,69,2,27,43,76&chtt=Default+chart+300x200&chxt=x,y&chxr=0,0,19|1,0,93&chco=ffa909&chg=25,33.33,3,3 "Default chart 300x200")

The same chart just wider and a bit thiner:

![Default chart 800x150](http://chart.googleapis.com/chart?cht=lxy&chs=800x150&chd=t:-1|43,15,30,57,48,26,31,82,83,25,18,33,100,90,28,69,2,27,43,76&chtt=Chart+800x150&chxt=x,y&chxr=0,0,19|1,0,93&chco=ffa909&chg=12.5,33.33,3,3 "Default chart 800x150")

With functions `setBlocksY` and `setBlocksX` you can set how many blocks you want to render for each axis or disable the grid.

    #PHP
    // Grid class supports chaining
    $chart->getGrid()->setBlocksY(5)->setBlocksX(4);

![Custom blocks count](http://chart.googleapis.com/chart?cht=lxy&chs=200x150&chd=t:-1|39,79,20,14,61,19,86,78,78,43,56,16,48,21,66,77,81,76,100,56&chtt=Custom+blocks+count&chxt=x,y&chxr=0,0,19&chco=ffa909&chg=25,20,3,3 "Custom blocks count")

    #PHP
    // Disable grid for y axis
    $chart->getGrid()->setBlocksY(0);

![No y grid](http://chart.googleapis.com/chart?cht=lxy&chs=200x150&chd=t:-1|61,43,17,98,25,43,73,15,35,46,47,40,76,49,100,45,81,99,41,51&chtt=No+y+grid&chxt=x,y&chxr=0,0,19&chco=ffa909&chg=33.3,0,3,3 "No y grid")

Note: Algorhitm for determinating block size will be improved in later versions. Now it's based just on the chart size, but it's necessary to take into account also values on a particular axis.

#####List of public methods

`void setBlocksX(integer $blocks)` - set number of blocks on x axis (default: auto)  
`integer getBlocksX()` - get number of blocks on x axis  
`void setBlocksY(integer $blocks)` - set number of blocks on y axis (default: auto)  
`integer getBlocksY()` - get number of blocks on x axis  
`void setLineSegmentLength(integer $length)` - set segment line length (default: 3)  
`integer getLineSegmentLength()` - get segment line length  
`void setBlankSegmentLength(integer $length)` - set blank segment length (default: 3)  
`integer getBlankSegmentLength()` - get blank segment length  
