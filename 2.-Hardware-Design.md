# Hardware Design
<a name="TOC"/>

* [Design Objectives](#designobjectives)
* [Block Diagram](#blockdiagram)
* [Bandpass Filter](#bandpass)
* [Tayloe Mixer](#tayloe)
* [Lowpass Filter](#lowpass)
* [Instrumentation Amplifiers](#inamps)
* [Local Oscillator](#oscillator)
* [Audio Section](#audio)



<a name="designobjectives"/>

## Design Objectives

The design objectives given to us by our Professor, Dr. Rob Frohne are listed below:
1.	Minimum discernible signal less than 1 uV.
2.	Good image rejection.
3.	Low noise figure.
4.	Inexpensive to build.

My project partner, Konrad McClure, and I, also set several design objectives of our own when designing our radio receiver. They are as follows:

-	**Simple design:**  We wanted our receiver design to be as straightforward as possible. We avoided using a transformer, and chose to use Dan Tayloe’s mixer design since it was simplistic and easy for us to understand.
-	**Ease of construction:**  Since we would be building these board in our homes, without all the tools available to us in the lab, we sought to minimize the amount of work necessary to construct our boards. This influenced many aspects of our design process: our part selection, our PCB layout, and our testing procedures.
-	**Ease and quality of amplification:**  One of the 

We designed our receiver to operate in the (5.000 - 10.000 MHz) band. This band was chosen because it is centered around the "40-meter" Amateur Radio band which supports communication worldwide and is considered one of the most reliable all-season long-distance communication bands. We also noticed by experimenting with an online SDR radio that there seemed to be a substantial number of stations available in that band. For simplicity sake, we kept the design to just one receiving frequency band.

We choose our intermediate frequency to be 10.7kHz. This is a standard value. 

[Back to Table of Contents](#TOC)

<a name="blockdiagram"/>

## Block Diagram

A block diagram of our SDR receiver is shown below in Figure 1:

![SDR Receiver Block Diagram](https://github.com/froeca/Software-Defined-Radio/blob/master/Images/Block_Diagram.png)

The design work is split into five sections namely;  bandpass filter (orange), Tayloe mixer (green), low-pass filter (orange), local oscillator (red) and audio section (blue). The five sections will be discussed below.

[Back to Table of Contents](#TOC)

<a name="bandpass"/>

## Bandpass Filter

By cascading a low-pass filter with a high-pass filter we can form a passive filter that passes a “band” of frequencies. We chose to use LC filters. This will help minimize the noise injected into our circuit. Due to the way electrons move within the resistor, signal noise is predominantly caused by high value resistors. Thus, we chose to avoid RL and RC filters. A simple block diagram for our bandpass filter is seen below:

(Insert image)

The passband for our filter is 5.000-10.000 MHz. Thus, defining our filter design parameters we have:

-	Bandwidth:  &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;	_bw_ = 5.000 MHz.
-	Center frequency: &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;	_f<sub>c</sub>_ = 7.500 MHz
-	Upper cut-off frequency:&ensp;	_f<sub>1</sub>_ = 10.000 MHz
-	Lower cut-off frequency:&ensp;	_f<sub>2</sub>_ = 5.000 MHz
-	Input impedance:  &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;	_Z<sub>in</sub>_ = 50 Ω
-	Output impedance: &ensp;&ensp;&ensp;&ensp;&ensp;	_Z<sub>out</sub>_ = 50 Ω

To get a good steep slope on the Bode magnitude plot while keeping the cost relatively low, we chose to use a 3rd order bandpass filter. Initially, we selected a series-first Butterworth filter topology due to the Butterworth’s maximally flat response and insensitivity to slight changes in component values. However, since we were planning to run our IC’s on a single supply, we needed to provide a DC offset to the RF input. One way to accomplish this is by means of a transformer, however, the simpler solution, or so we thought, was to switch filter topologies. Using a series-first Bessel filter allowed us to use a voltage divider to generate our DC bias point.

The bandpass filter with ideal component values is seen below. 

**(insert image)**

Our filter design from the schematic (v3a) that we built is seen below with the actual component values. Somehow, our component values got messed up in the throes of design, testing, and purchasing of parts. This issue has been fixed in our updated schematic (v3b). The difference between our filter and the designed filter, can be visualized in **XXXXX**.

To keep costs low, we are using 10% capacitors and hand-wound toroidal inductors. Information on what toroid cores we are using and the number of turns necessary to get the specified inductance is shown below:

| Ref: | L(nH) | Toroid: | A<sub>L</sub> (nH/turn<sup>2</sup>) | # of turns |
| ---- |:---:| --- | --- | ----- |
| L1   | 200 | T37 |  3  | 8.165 |
| L2   | 1300 | T50 |  4  | 18.028 |
| L3   | 1300 | T50 |  4  | 18.028 |

[Back to Table of Contents](#TOC)

<a name="tayloe"/>

## Tayloe Mixer

For our quadrature mixer, we chose to follow the design outlined in Dan Tayloe’s paper on his Tayloe detector (“Ultra Low Noise, High Performance, Zero IF Quadrature Product Detector and Preamplifier.”) We appreciated the Tayloe mixer design due to its simplicity and excellent performance. The basic structure of a Tayloe mixer can be seen below. 

**(Insert photo)**

The Tayloe mixer is essentially a four-position switch that cycles at the local oscillator frequency. Sampling capacitors are placed such that the signal is sampled four times each period of the RF. Differentially summing the outputs produces the I and Q signals at the intermediate frequency. Expressing this mathematically, the output frequency of the I and Q signals is equal to the difference between the RF frequency and ¼ of the local oscillator frequency. 

_f<sub>IF</sub> = f<sub>RF</sub> - ¼f<sub>LO</sub>_

Since we are aiming for an intermediate frequency of _f<sub>IF</sub>_ = 11.7 kHz, with 5.000 MHz < _f<sub>RF</sub>_ < 10.000 MHz, the local oscillator frequency will roughly be four times the RF frequency. Thus, maximally _f<sub>LO</sub>_ will be about 40MHz. At this frequency, it is imperative that switching delays be minimized. We chose to use a fast-switching multiplexer (SN74CBT3253) in our design. The propagation delay of the SN74CBT3253 is maximally:    _t<sub>pd</sub>_ = 6.6 ns  at a supply voltage of 4.0 V. This is considerably less than the period of a 40 MHz signal (25 ns). Thus, the SN74CBT3253 satisfied our need for a high-speed switch. 

The SN74CBT3253 were also attractive for their low on-state resistance (_r<sub>on</sub>_ = 7 Ω max), and their cheap price ($0.58) and availability on Digi-Key. Unfortunately, the SN74CBT3253 is a 16-SOIC surface-mount package type which made hand soldering to our PCB more difficult. 

Each sampling capacitor form an RC low-pass filter with the 50 Ω output impedance of the bandpass filter. Our capacitor values were chosen based on simulation and testing done in LTSPICE.

Below is our Tayloe mixer design. It consists of the SN74CBT3253, 1:4 FET multiplexer that switches the signal to each of the four sampling capacitors.

**(Insert image)**

[Back to Table of Contents](#TOC)

<a name="lowpass"/>

## Lowpass Filter



[Back to Table of Contents](#TOC)

<a name="inamps"/>

## Instrumentation Amplifiers

To differentially sum the signals sampled from the Tayloe mixer we chose to use an instrumentation amplifier. This was done for four reasons: 
1.	**Eliminate gain variance:** During our simulations with a normal op-amp we noticed that the gain deviated from what we had designed it for. The issue we faced was that the gain of the circuit was affected negatively by the input impedance seen through the Tayloe mixer. In addition, potential resistor mismatches could throw off our gain To avoid these issues, we chose to use an instrumentation amplifier in which the gain is set via _one_ external resistor.
2. **Lower noise:** Since we were aiming to sum a small differential voltage through our instrumentation amplifiers, we wanted to make sure that as little noise was introduced as possible. Instrumentation amplifiers typically offer lower noise than standard operational amplifiers.
3.	**Reduce common-mode gain:** Instrumentation amps also provide very high common mode rejection ratio much greater than a normal operational amplifier. It was very important to us that the common-mode gain be reduced so that our output I and Q signals did not saturate and were the same in amplitude. 
4.	**Have more control over the gain:**  Since the gain resistor is internal, we were able to simply add jumpers in parallel with our gain resistor, allowing the ability to increase/reduce the gain relatively easily. 

After much research, we settled on the INA821ID amplifiers. They suit the needs of our circuit quite well. The advantages we noticed were:

-	Low noise:&ensp;&ensp;&ensp;&ensp;      7 nV/√Hz
-	Single supply:&ensp; 	4.5 V to 36 V
-	High CMMR:&ensp;&ensp; 	CMMR > 92 dB

The price ($5.15) was considerably less than other low-noise instrumentation amplifiers available on Digi-Key. A downside of the INA821IDs was the fact that they were surface mount parts. 

Below is the schematic for our instrumentation amplifiers:

**(Insert image)**


[Back to Table of Contents](#TOC)

<a name="oscillator"/>

## Local Oscillator

For our local oscillator, we chose to use the SI5351-AB-GT clock generator due to Professor Frohne’s familiarity with the device and the availability of software. While the SI5351-AB-GT was a nice cheap option, its insanely small size and surface mount package type made the clock generator incredibly hard to hand solder. 

The SI5351-AB-GT is driven by an external crystal. Per the datasheet, the crystal must have a frequency of 25 or 27 MHz, and a load capacitance anywhere between 6-12 pF. We chose to use the ATS250 crystal primarily due to its low cost ($0.37) and availability on Digi-Key. 

A divide by four Johnson counter was used to control the select lines of the mux. The 74AC74 D-latches were selected based on their low propagation delay ( >10.5 ns typical ) and their familiar through-hole package. 
Below is a schematic of our local oscillator digital circuitry:

**(Insert image)**

[Back to Table of Contents](#TOC)

<a name="audio"/>

## Audio Section


