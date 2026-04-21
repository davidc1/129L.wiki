## Raspberry Pi pinout

Documentation for the pinout board on your Raspberry Pi can be found either by typing `pinout` in your Raspberry Pi terminal, or at [pinout.xyz](https://pinout.xyz/).

![Raspberry Pi pinout diagram](https://cdn.sparkfun.com/assets/learn_tutorials/1/5/9/5/GPIO.png)

IC2 description and SDA/SCL pins: [link](https://pinout.xyz/pinout/i2c)

More details: ["A basic guide to I2C"](https://www.ti.com/lit/an/sbaa565/sbaa565.pdf?ts=1776750301405&ref_url=https%253A%252F%252Fduckduckgo.com%252F)

## Setting up your Pi to interact with external hardware

Before setting up a conda environment: `sudo apt install swig python3-dev gcc`

Conda environment for Hardware work:

```
conda create -n RPiHW python=3.11
conda activate RPiHW
conda install scipy
conda install numpy
conda install matplotlib
conda install jupyter
```

Now install hardware-related packages:

```
pip install lgpio
pip install adafruit-blinka
pip install adafruit-circuitpython-mcp9808
```

You can find adafruit packages and example code in their [github repo](https://github.com/adafruit/Adafruit_Blinka).

## Temperature sensor MCP9808 by Adafruit 

Manufactuer info: [https://www.adafruit.com/product/5027](https://www.adafruit.com/product/5027)

Here is a simple script to read values from your temperature sensor:

```
import time
import board
import adafruit_mcp9808

# Initialize I2C bus and sensor
i2c = board.I2C() 
mcp = adafruit_mcp9808.MCP9808(i2c)

while True:
    tempC = mcp.temperature
    tempF = tempC * 9 / 5 + 32
    print(f"Temperature: {tempC:.2f} C | {tempF:.2f} F")
    time.sleep(2)
```

## 12Bit ADC+PGA [ADS1015]

Links: [documentation](https://blog.adafruit.com/2012/10/26/new-product-ads1015-12-bit-adc-4-channel-with-progrmmable-gain-amplifier/) and [data-sheet](https://cdn-shop.adafruit.com/datasheets/ads1015.pdf)

To use the ADS1015:

```
conda activate RPiHW
pip install adafruit-circuitpython-ads1x15
```

Example code:

```
python
import time
import board
import busio
import adafruit_ads1x15.ads1015 as ADS
from adafruit_ads1x15.analog_in import AnalogIn

# Initialize I2C bus and ADC
i2c = busio.I2C(board.SCL, board.SDA)
ads = ADS.ADS1015(i2c)

# Define the analog input (Channel 0)
chan = AnalogIn(ads, ADS.P0)

print(f"{'Voltage (V)':>10}")

while True:
    # Read voltage directly
    print(f"{chan.voltage:>10.3f}")
    time.sleep(1)
```

ADS gain configuration:

[github.com/robert-hh/ads1x15](https://github.com/robert-hh/ads1x15)