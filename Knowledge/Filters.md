# Filters

See also [FIR Filter](FIR%20Filter.md)



When considering filters in signal processing (simulation), we have to consider what kind of physical system we are considering. In my context, this mainly comes down to optical vs. electrical signals.



### Electrical signals

Electric signals (e.g. voltages, currents) are purely real quantities. They possess Hermitian (or conjugate symmetric) spectra. This means that the information in the negative frequency half of the spectrum is a complex conjugate copy of the positive half, and therefore all information is contained in one half of the spectrum. A real valued signal with a symbol rate of Rs Baud can be reconstructed from the positive half of it's spectrum that spans Rs/2 Hz.

When we consider filtering in the electrical domain, a lowpass filter is actually a lowpass filter. At DC, it should not attenuate the signal. At f_3dB, the power of the signal should be attenuated by 3 dB. Since we do not (really) consider negative frequencies, a filter with a bandwidth of Rs/2 Hz should not impair a signal with a baud rate of Rs Baud.

### Optical signals

When simulating optical signals, what we represent numerically is not he signal (centered around f_c) but  rather the magnitude and phase of the signal's slowly varying envelope. We cannot always assume Hermitian symmetry of the spectra.

A lowpass filter, applied to a signal that we consider to be optical, is then actually a bandpass centered around the optical carrier. The bandwidth of the filter then specifies the entire bandwidth, including the negative frequencies.
