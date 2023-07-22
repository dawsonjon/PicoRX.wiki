Software Design
===============

The Raspberry Pi Pico contains a dual core processor. The first core handles the user interface, driving the display, rotary encoder, push buttons, and an flash interface. The second core is dedicated to implementing the DSP functions. The cores communicate using control and status structures, these structures are protected by mutexes. Control and status data is passed between the two cores periodically.

ADC Interface
-------------

The ADC interface is configured into round-robin mode. Two DMA channels are used to transfer blocks of 4000 samples from the ADC to memory. The DMA channels are configured in a ping-pong fashion using DMA chaining. When each DMA channel completes, the other DMA channel automatically starts. The DMA chaining allows the ADCs to be read autonomously, without placing any load on the CPU. 

Real-time Processing
-------------------

As each DMA transfer the `process_block function` is called. The `process_block` function takes a block of I/Q samples and outputs a block of Audio samples. At a sample rate of 500kSamples/s that gives us a realtime deadline of 8ms to process each block. At a CPU frequency of 125MHz that means that we have exactly 1 million clock cycles for each block. After the work is complete, a timer measures the idle time until the next block is complete. The CPU utilitation can be calculated as `utilisation = (8ms - idle_time)/8ms`, its useful to monitor the CPU utilisation during development so that the impact of each change can be assessed. The `process_block` function is the only part of the software that is time critical, and this part of the software uses fixed-point arithmetic and is run from RAM to maximise performance. The other parts of the software aren't particularly critical so it is run from flash and floating-point operations are used freely.

DC removal Shift
----------------

The first task is to remove DC, this is achieved by accumulating the samples in each block, the accumulated value represents the DC level, this value is then subtracted from the next block. This turns out to be slightly faster than using a DC blocking filter. At this point, the DC removal process isn't that critical. The recever uses a low-IF so the wanted signal is always offset from DC by a few kHz. Once we have frequency shifted the signal, any remaining DC is outside the passband and is removed by the decimating filters. At first I subtracted 2048 from the raw (unsigned) ADC sample to give a signed value. It turned out that this process was redundant, if we leave out the subtraction the DC removal process sees this as an additional DC level of 2048 and removes it anyway.

Frequency Shift
---------------

Before the samples can be frequency shifted, we need to convert the samples into complex format. The round-robin ADC alternates between I and Q samples, so even numbered samples will be I and odd numbered samples will be Q. The "missing" samples need to be replaced by zeros.

```
int16_t i = (idx&1^1)*raw_sample; //even samples contain i data
int16_t q = (idx&1)*raw_sample; //odd samples contain q data
```

Since the RP2040 is able to perform a multiply in one clock cycle, it ended up being faster to multiply the sample by 1 or zero than to select a sample using the ternary `idx&1?raw_sample:0` syntax. This might not be true on other platforms. Once the signal is in complex format we can frequency shift the wanted signal to the centre of the spectrum using a complex multiply by a fixed frequency tone.

There are two components to the frequency offset, the first is compensating for the limited resolution of the quadrature oscillotor (the difference between the frequency we wanted and the frequency we actually got). The other component is the low-IF offset we have deliberately introduced to move the wanted signal away from DC. There tends to be a lot of interference close to DC caused by LO leakage, mains hum, etc. Applying a frequency offest allows us to filter out this interference.

We need to create a complex tone to "wipe-off" the frequency offset the. We can't calculate sin and cos values fast enough for real-time operation, so we precalculate a lookup table of 2048 values representing a full cycle. Some memory is saved by using the same lookup table for sin and cos values, applying a pi/2 phase shift. The values are scaled to give 15 fraction bits, with a magnitude just less than one to make full use of the available 16-bits without causing overflow.

```
//pre-generate sin/cos lookup tables
float scaling_factor = (1 << 15) - 1;
for(uint16_t idx=0; idx<2048; idx++)
{
    sin_table[idx] = sin(2.0*M_PI*idx/2048.0) * scaling_factor;
}
```

Each sample, the 32-bit phase accumulates a samples worth of phase change (frequency). The 32-bit phase and frequency values are scaled so that `0 to (2^32)-1` represent the range `0 to (almost)2*pi`. The 11 most significant bits of a phase accumulator are used as an index into the lookup tables. Although only 11 bits of the phase accumulator are used to index the lookup table, the phase is accumulated to a much higher resolution. The rounding error caused by truncating the 21 least significant bits causes short term phase jitter, but this will tend to be componsated for in later cycles giving us a very precise average frequency in the long term.

```
const uint16_t phase_msbs = (phase >> 21);
const int16_t rotation_i =  sin_table[(phase_msbss+512u) & 0x7ff]; //32 - 21 = 11MSBs
const int16_t rotation_q = -sin_table[phase_msbs];
phase += frequency;
```

The rotation can then be applied to the signal using a complex multiply resulting in the wanted signal being shifted to the
centre of the spectrum. The result of the multiplication now has an extra 15 fraction bits that need to be removed. The truncation causes about 1/2 and LSB of negative bias. This can be problematic later in the signal processing (particularly for CW signals where we deliberately shift DC into the audible range). We could use a better rounding method here to eliminated the bias, but this would require significant extra CPU cycles in a critical part of the software. A much more efficient approach is to estimate the bias intoduced in each stage of the processing, this can then be compensated in one place (after decimation). 

```
const int16_t i_shifted = (((int32_t)i * rotation_i) - ((int32_t)q * rotation_q)) >> 15;
const int16_t q_shifted = (((int32_t)q * rotation_i) + ((int32_t)i * rotation_q)) >> 15;
```

Decimation
----------

At this point, we are still working at a sampling rate of 500kSamples/s which is much more than we need. The highest bandwidth signal we are trying to handle is an FM signal with 9kHz of bandwidth. At this stage we can reduce the sample rate by a large factor, this will reduce the computational load in later stages by the same factor. In the design the round-robin IQ sampling introduces images in the outer half of the spectrum. These images are also removed during the decimation process.

This design uses a combination of [CIC](https://tomverbeure.github.io/2020/09/30/Moving-Average-and-CIC-Filters.html) and [half-band](https://tomverbeure.github.io/2020/12/15/Half-Band-Filters-A-Workhorse-of-Decimation-Filters.html) filters to perform decimation leaving us with a narrow spectrum.

![decimating filters](https://raw.githubusercontent.com/wiki/dawsonjon/PicoRX/images/decimating_filters.png)

The CIC is a very efficient filter design, but it doesn't have very sharp edges which can lead to aliasing at the edge of the spectrum. These aliases are removed in the first half-band filter before a further decimation by a factor of 2. A second and final half-band filter removes any aliases still remaining at the band edge, the final half-band filter is a higher order filter giving crisper edges. No decimation is performed in the final stage, so as not to introduce any further aliases.

In this design, the decimation factor is adjusted depending on the mode resulting in a different final sampling rate and bandwith. This is an extremely simple and efficient way to vary the bandwidth of the final filter.

| Mode | Decimation CIC | Decimation HBF 1 | Post Decimation Sample Rate (Hz) | Post Decimation Bandwidth (Hz) |
|------|----------------|------------------|-------------|-----------|
| AM   | 20             | 2                | 12500       | 6250      |
| CW   | 20             | 2                | 12500       | 6250 (more filtering needed)      |
| SSB  | 25             | 2                | 10000       | 5000 (more filtering needed)     |
| FM   | 14             | 2                | 17857       | 8929      |


Deodulation AM
--------------

In this project, AM demodulation is achieved by taking the magnitude of the complex sample. To avoid the use of square roots, a more efficient approximation of the magnitude is calculated. This is calculated using the min/max approximation, based on a method I found here [approximate magnitude](http://dspguru.com/dsp/tricks/magnitude-estimator/).

```
uint16_t rectangular_2_magnitude(int16_t i, int16_t q)
{
  //Measure magnitude
  const int16_t absi = i>0?i:-i;
  const int16_t absq = q>0?q:-q;
  return absi > absq ? absi + absq / 4 : absq + absi / 4;
}
```
The AM carrrier now looks like a large DC component which is removed using a DC canceling filter.
```
int16_t amplitude = rectangular_2_magnitude(i, q);
//measure DC using first order IIR low-pass filter
audio_dc = amplitude+(audio_dc - (audio_dc >> 5));
//subtract DC component
return amplitude - (audio_dc >> 5);
```
This is one of the simplest methods of AM demodulation, implementing a syncronous AM detector should give improved performance.

Deodulation FM
--------------

FM demodulation uses a similar approach to the AM demodulator. This time, we take the change in phase from one sample to the next. I found a phase approximation in the same place as I found the magnitude approximation [approximate phase](https://dspguru.com/dsp/tricks/fixed-point-atan2-with-self-normalization/) and modified it for this application. I scaled the output to use the full range of a 16-bit integer. That way, I get the best possible resolution from the 16-bit number, and phase wrapping comes for free when the integer overflows.

```
int16_t rectangular_2_phase(int16_t i, int16_t q)
{

   //handle condition where phase is unknown
   if(i==0 && q==0) return 0;

   const int16_t absi=i>0?i:-i;
   int16_t angle=0;
   if (q>=0)
   {
      //scale r so that it lies in range -8192 to 8192
      const int16_t r = ((int32_t)(q - absi) << 13) / (q + absi);
      angle = 8192 - r;
   }
   else
   {
      //scale r so that it lies in range -8192 to 8192
      const int16_t r = ((int32_t)(q + absi) << 13) / (absi - q);
      angle = (3 * 8192) - r;
   }

   //angle lies in range -32768 to 32767
   if (i < 0) return(-angle);     // negate if in quad III or IV
   else return(angle);
}
```
The approximate method agrees quite closely with the ideal output.
![phase approximation](https://raw.githubusercontent.com/wiki/dawsonjon/PicoRX/images/phase_approximation.png)

Its now quite simple to demodulate an FM signal by comparing the phase of each sample with the phase of the previous sample.
```
int16_t phase = rectangular_2_phase(i, q);
int16_t frequency = phase - last_phase;
last_phase = phase;
return frequency;
;
```
This is one of the simplest methods of FM demodulation but there are other demodulation method that give better performance.

Deodulation SSB
---------------

![SSB Filtering](https://raw.githubusercontent.com/wiki/dawsonjon/PicoRX/images/SSB_Modulator.svg)

At the output of the decimator we have a complex signal with 5kHz of bandwith covering the frequency range from -2.5kHz to +2.5kHz. The positive frequencies represent the upper sideband and the negative frequencies contain the lower sideband. We only want one of the sidebands. The opposite sideband might contain another signal or interference so we would like to filter it out.

An efficient method of filtering an SSB signal is to up-shift the frequency by Fs/4 using a complex multiplier, filter the signal using a symmetrical half-band filter retaining only the negative frequency components. The frequency is then down-shifted by Fs/4 leaving only the lower sideband. 

Fs/4 is chosen because it can be implemented efficiently. A complex sine wave with a frequency of Fs/4 consists of only 0,1 and -1. Multiplication by 0, 1, or -1 can be implemented using trivial arithmetic operations, no multiplications or trigonometry are needed. 

Choosing a half-band filter -Fs/4 to Fs/4 allows further improvements in efficiency. The kernel of a half-band filter is symmetrical, potentially this can approximately halve the number of multiplication operations, or halve the number of kernel values that need to be stored. In addition to this about half of the kernel values are 0, again approximately halving the number of multiplications. Overall, this filtering operation reduces the number of multiplications needed by an approximate factor of 4.

The structure as shown leaves the lower sideband part of the signal. An upper sideband signal could be generated by first down-shifting the frequency, and then up-shifting. 
```
if(mode == USB)
{
  ssb_phase = (ssb_phase + 1) & 3u;
}
else
{
  ssb_phase = (ssb_phase - 1) & 3u;
}

const int16_t sample_i[4] = {i, q, -i, -q};
const int16_t sample_q[4] = {q, -i, -q, i};
int16_t ii = sample_i[ssb_phase];
int16_t qq = sample_q[ssb_phase];
ssb_filter.filter(ii,  qq);
const int16_t audio[4] = {-qq, -ii, qq, ii};
return audio[ssb_phase];
```

Once we have filtered out the opposite sideband we are left with only 2.5kHz of bandwidth. We can now discard the imaginary component leaving us with an real audio signal.

Demodulation CW
---------------

CW signals use much less bandwith than speech, many CW signals can be be accomodated within the bandwidth of a speech signal. To pick out an individual signal we need a much narrower filter. To achieve this we use a second decimation filter of exactly the same design. This time the CIC has a decimation rate of 10, followed by two half band filters giving a final bandwidth of 150Hz. The resulting signal sits at or around DC, so it isn't audible. To convert the signal into an audible tone we need to apply a frequency shift by mixing with a CW sidetone. This uses the same frequency shifting technique described above. The same sin lookup table is used, with a new phase accumulator tuned to the sidetone frequency. Since we are planning to throw away the imaginary (Q) part of the signal, we don't bother to calculate it in the first place.

```
if(cw_decimate(ii, qq)){
    cw_i = ii;
    cw_q = qq;
}
cw_sidetone_phase += cw_sidetone_frequency_Hz * 2048 * decimation_rate * 2 / adc_sample_rate;
const int16_t rotation_i =  sin_table[(cw_sidetone_phase + 512u) & 0x7ffu];
const int16_t rotation_q = -sin_table[cw_sidetone_phase & 0x7ffu];
return ((cw_i * rotation_i) - (cw_q * rotation_q)) >> 15;
```
