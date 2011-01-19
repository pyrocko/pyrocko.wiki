Load a file, low pass filter, save

    from pyrocko import io

    traces = io.load('test.mseed')
   
    for tr in traces:
        tr.lowpass(4, 0.02)
    
    io.save(traces, 'filtered.mseed')
