## Battery and Memory
These calculators were built using [CALCONIC_](https://app.calconic.com) and are part of blog posts on [my weblog](http://gaidi.ca/weblog).
* [Battery Capacity from Body Weight](https://www.calconic.com/calculator-widgets/battery-capacity-from-body-weight/5dd9e6688684ea001eb016b4)
* [Battery Life Estimate](https://www.calconic.com/calculator-widgets/battery-life-estimate/5dd9ea448684ea001eb016b7)
* [Determine Battery Capacity and Weight from Volume](https://www.calconic.com/calculator-widgets/determine-from-volume/5dd9d0ed8684ea001eb016a3)
* [Long-term Memory Storage Calculator](https://www.calconic.com/calculator-widgets/memory-calculator/5ddc64928684ea001eb0189c)
* [Solar Charging LiPo Battery](https://www.calconic.com/calculator-widgets/solar-charging-lipo/5df0022064f5a700295764ad)

### Low-power Modes
There are several key strategies (software and hardware) to maintain low-power. Some code examples are located in the [ARBO Arduino repository](https://github.com/mattgaidica/ARBO_Arduino).
* Use FRAM (~8MB of storage, >5 minutes of streaming data) as temporary data storage to mitigate power costs of the uSD card (1mV vs. 13mV)
* Use accelerometer or real-time clock (RTC) interrupts to wake the device when needed
* Shutdown serial ports when unused
* Shutdown bipolar supplies when unused

### Placement in Animals
Batteries are typically housed in the same case as the electronic components. A modular design, although potentially more challenging from a surgical point of view, may be useful for several reasons:
1. Battery size could be changed based on study needs (potentially reducing weight).
2. Bio-logger electronics can be more strategically placed for recording fidelity (e.g., near the skull).
3. Batteries could be 'hot-swapped' for long-term studies without modifying bio-logger placement.
4. Modular 'packs' open the possibility of designing wireless charging systems that are more optimally placed.

Related Literature:
* [Batteries used to Power Implantable Biomedical Devices](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3811938/)
* A commentary on [why implanting bio-loggers](https://onlinelibrary.wiley.com/doi/pdf/10.1111/1749-4877.12364) may be the best and most ethical option

## Biopotentials
* [The Source of EEG](http://www.opensourceinstruments.com/Electronics/A3019/EEG.html) is a very in-depth look at where electrodes should be placed and where the signals being recorded are actually generated in the brain.
