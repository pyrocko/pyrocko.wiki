## Load, filter, save

Read a test file ([test.mseed](http://kinherd.org/test.mseed)), containing a three component seismogram, apply Butterworth lowpass filter to the seismograms and dump the results to a new file.

    from pyrocko import io

    traces = io.load('test.mseed')
   
    for tr in traces:
        tr.lowpass(4, 0.02)   # 4th order, 0.02 Hz
    
    io.save(traces, 'filtered.mseed')

