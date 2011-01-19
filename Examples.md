## Load, filter, save

Read a test file ([test.mseed](http://kinherd.org/test.mseed)), containing a three component seismogram, Butterworth lowpass filter the seismograms and dump the filtered seismograms to a new file.

    from pyrocko import io

    traces = io.load('test.mseed')
   
    for tr in traces:
        tr.lowpass(4, 0.02)
    
    io.save(traces, 'filtered.mseed')

