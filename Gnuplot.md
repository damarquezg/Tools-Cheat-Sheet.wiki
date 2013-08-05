Enter gnuplot environment with `gnuplot` command. In the interactive shell you can use the following commands.

## load

To load a command file, which contains other commands for the gnuplot interactive shell. Lines starting with **#** are ignored.

    load "plot_data.gnuplot"


You can also directly load it when starting gnuplot, in shell:

    $> gnuplot -persist plot_data.gnuplot


## set

**Axes ranges**

    set xrange [0:1000]
    set yrange [-100:100]
    set x2range [0:100]
    set y2range [-10:10]
    set autoscale


**Axes tics**

    set ytics nomirror
    set y2tics -3.5,0.5,3.5
    set y2tics auto


**Axes labels**

    set xlabel ""
    set ylabel ""
    set x2label ""
    set y2label ""


**Graph title**

    set title ""

**Multiplot**

    set multiplot
    set size 0.5,1.0
    set origin 0,0
    plot <...>
    set size 0.5,1.0
    set origin 0.5,0
    plot <...>
    unset multiplot


**Size ratio (1 to have same scale on x and y axis)**

    set size ratio 1

**New plot window**

    plot <...>
    set term wxt 1
    plot <...>
    set term wxt 2
    plot <...>


**Clear window**

    clear


## plot

### Plot data from a file

**With only one or two columns in the file**

    plot "data.dat"


**Specifying columns to use. If only one is specified, entry number (line number) is used for x**

    plot "data.dat" using 4
    plot "data.dat" using 4:5

**Specifying lines to use (every 2 lines from line 50 to line 1050)**

    plot "data.dat" using 4:5 every 2::50::1050

**Several curves in the same plot**

    plot "data1.dat" using 4:5, "data2.dat" using 6:7

**Functions titles**

    plot "data1.dat" using 4:5 t "my curve"

**Colors**

    show palette colornames
    plot "data1.dat" using 4:5 lt rgb "red"
    plot "data1.dat" using 4:5 lt rgb "#FF0000"

To have a color depending on your data you will need to generate a
sixth column in your data file. This 6th column should be filled with hexadecimal representing colors (0xFF0000 would mean Red) according to your arbitrary look up table. Then you can draw your data with :

    plot "data1.dat" using 4:5:6 lc rgb variable
    plot "data1.dat" using 4:5:6 lt rgb variable

Very useful if you want to visualize more than 2D data (plot) or more than 3D data (splot). The key word _variable_ would always need this extra column (an extra column for each "variable"). Other ways to use colors are covered in Gnuplot's Manual & Examples. 

**Axes : x1y1 (bottom-left), x2y2 (top-right), x1y2, x2y1**

    plot "data1.dat" using 4:5 axes x1y1, "data2.dat" using 6:7 axes x1y2

If you want to display different tics on y2 axis, do before the plot command:

    set ytics nomirror
    set y2tics -3.5,0.5,3.5
    # or
    set y2tics auto


**Line type**

    # line
    plot "data1.dat" using 4:5 with lines
    # line with custom style
    plot "data1.dat" using 4:5 with lines linestyle 1
    # line with custom line width
    plot "data1.dat" using 4:5 with lines lw 4
    # points
    plot "data1.dat" using 4:5 with points
    # points of custom type
    plot "data1.dat" using 4:5 with points pt 19
    # labels in addition to points
    plot "data1.dat" using 4:5:1 with labels offset 0.7,0.7
    # to find out point types and line width available

**Arithmetics on columns**

    plot "data1.dat" using 4:($5/2+14)
    # where $n means column n

You can use very complicated formulas, define functions and do computations before the plot command. For instance to rotate and translate a trajectory before to display it:

    theta=7.72 * (2*pi/360)
    dx=6.7866
    dy=10.1704
    rotation_x(x,y)=(x-dx)*cos(theta)-(y-dy)*sin(theta)
    rotation_y(x,y)=(x-dx)*sin(theta)+(y-dy)*cos(theta)

    plot "gps.dat" using (rotation_x($3,$4)):(rotation_y($3,$4))


**Using cumulated values of a column**

    plot "< awk '{sum=sum+$2; print sum,$6}' idSlamDala.dat" using 1:2
    # sum of column 2


**Plotting one curve with values from different files**

    plot "< paste file1.dat file2.dat" using 1:($4-$2)


## File outputs
In general be sure that you don't have another "set term" command in your plotting code.

**EPS and PDF:**

    set terminal postscript eps color "Times-Roman" 16
    set output 'plot.eps'

    # you plotting code (can be included using the load command)

    set output
    !epstopdf --outfile=plot.pdf plot.eps
    quit

**PNG:**

    set terminal png size 450,360 small
    set output 'plot.png'

    # you plotting code (can be included using the load command)

    quit


**SVG:**

    set terminal svg rounded size 450,360
    set output 'plot.svg'

    # you plotting code (can be included using the load command)

    set output
    !gzip -S z plot.svg
    quit

## Example

This is a good start point for your scripts:

    #!gnuplot
    set term wxt size 1024,768
 
    # file to plot:
    file="rtslam.log"
 
    # to have smaller crosses:
    set pointsize 0.3333333333333
 
    # to have the same scale along x and y axis:
    #set size ratio -1
 
    # to display a grid:
    #set grid
 
    # to have a different left y axis:
    set y2tics auto
    set ytics nomirror
 
    # titles
    set title "Accelerometer biases and g estimation"
    set xlabel "Time (s)"
    set ylabel "Acceleration (m/s2)"
    set y2label "Angle (deg)"
 
    # to define some functions:
    norm3(x,y,z)=sqrt(x*x+y*y+z*z)
    pitch(x,y,z) = atan2(-x, z)*180/pi
    roll(x,y,z) = atan2(y, z)*180/pi
 
    # to define some variables:
    t0=1281469302
 
    # now plot:
    plot \
        file using ($1-t0):15 with points pt 1 lt rgb "red" title "Bias AX", \
        file using ($1-t0):16 with points pt 1 lt rgb "dark-red" title "Bias AY", \
        file using ($1-t0):17 with points pt 1 lt rgb "orange" title "Bias AZ", \
        file using ($1-t0):(norm3($21,$22,$23)/100) with points pt 1 lt rgb "blue" title "Norm g / 100", \
        file using ($1-t0):(pitch($21,$22,$23)) axes x1y2 with points pt 1 lt rgb "green" title "Pitch g", \
        file using ($1-t0):(roll($21,$22,$23)) axes x1y2 with points pt 1 lt rgb "dark-green" title "Roll g"
 
    # prevent window from closing at the end
    pause -1