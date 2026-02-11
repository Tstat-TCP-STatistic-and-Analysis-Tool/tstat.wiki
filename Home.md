Tstat analyzes network traffic and generates three different types of measurement collections:
- [Histograms](http://www.tstat.polito.it/HOWTO.shtml#histo) storing the distribution of a given quantity during a time interval.
- [Round Robin Database](http://www.tstat.polito.it/HOWTO.shtml#rrd) stores the same quantities, but uses the [RRD](http://people.ee.ethz.ch/~oetiker/webtools/rrdtool/) interface.
- [Log files](http://www.tstat.polito.it/HOWTO.shtml#log) storing a complete transport-level log of all the measured parameters.