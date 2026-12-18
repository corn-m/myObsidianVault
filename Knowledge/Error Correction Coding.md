# Error Correction Coding

Sometimes, people refer to the maximum tolerable BER for forward error corretction (FEC) in transmission systems. This number describes how many errors can be tolerated at the input of a FEC device. 



From *Essiambre - Capacity Limits of Optical Fiber Networks*:

> The term “capacity,” in the sense of Shannon, is defined as the maximum information rate (averaged over long data sequences) that can be guaranteed for an arbitrarily low but nonzero BER. The system is then declared “error free.” For hero experiments, the minimum acceptable BER was initially set to $10^{-9}$ (at a time when forward-error correction (FEC) was not used in fiberoptic communication). With the introduction of FEC in the mid 1990s, system experiments started to include a coding bit-rate overhead of typically 7%, and declared “error-free” transmission if the measured BER was at least as good as the value needed at the input of state-of-the-art (hard-decision) FEC devices such that the FEC output BER would be between $10^{-12}$ in the late 1990s to as low as $10^{-16}$ today. With advances in FEC technology [77]–[79] the required value for the measured input BER has shifted from $6 \times 10^{-5}$ [80] for first-generation 7% Reed–Solomon FEC to $3.8 \times 10^{-3}$ for second-generation FECs [79]. Codes with higher overheads (on the order of 25%) have been investigated and used mostly in the context of submarine systems so far. They require about a BER of $2 \times 10^{-2}$ at the FEC input [79]. Note that all these codes guarantee the correction at the prescribed input BER only for uncorrelated errors such as for the AWGN channel.
