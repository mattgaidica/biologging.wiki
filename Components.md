## Microcontroller
The [32-bit Cortex M0 processor](https://developer.arm.com/ip-products/processors/cortex-m/cortex-m0-plus) has many peripherals, several low-power modes, and is amenable to the Arduino framework. Adafruit's [Adalogger](https://www.adafruit.com/product/2796) schematizes the M0 with power regulation, USB programming, and an SPI interface with a micro SD card.

## Bio-potentials
Texas Instruments makes low-noise, low-power, 24-bit ADCs optimized for biopotential recordings in the ADS129x line. The newer [ADS1299](http://www.ti.com/product/ADS1299) is ideal for EEG recordings due to a lower noise profile (used by [Open BCI](https://openbci.com)). However, if signals are coming from implanted electrodes (e.g., EMG, ECG, ECoG), the power savings of the earlier [ADS1294](http://www.ti.com/product/ADS1294) make it an ideal alternative for bio-logger projects. A few papers have explored these as analog front-ends:
* [Analog front-ends comparison in the way of a portable, low-power and low-cost EMG controller based on pattern recognition](https://ieeexplore.ieee.org/document/7318805)
* [An EEG Experimental Study Evaluating the Performance of Texas Instruments ADS1299](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6263632/)

## Accelerometry
Deciphering how motion maps onto behavior without video has been tackled using a number of [classification algorithms](https://doi.org/10.1002/ece3.4786). The [MPU-9250](https://www.invensense.com/products/motion-tracking/9-axis/mpu-9250/) which is a “System in Package” (SiP) combining the MPU-6500 (a 3-axis gyroscope and 3-axis accelerometer) and the AK8963 (a 3-axis magnetometer). The MPU-6500 has 16-bit precision and is accessible over the I2C or SPI bus. The MPU-9250 not only has [community support](https://learn.sparkfun.com/tutorials/mpu-9250-hookup-guide?_ga=2.176888357.1271350518.1559185165-419361146.1558213201) but includes advanced features such as low-power modes and hardware interrupts based on user-selected movement thresholds. The magnetometer also enables one-way communication to the system using a magnet (or coil).

* Memory
FRAM and uSD

* Battery