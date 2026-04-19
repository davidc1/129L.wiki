
Documentation for the pinout board on your Raspberry Pi can be found either by typing `pinout` in your Raspberry Pi terminal, or at [pinout.xyz](https://pinout.xyz/).

Before setting up a conda environment: `sudo apt install swig python3-dev gcc`

Conda environment for Hardware work:

```
conda create -n RPiHW python-3.11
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

Temperature sensor MCP9808 by Adafruit: [https://www.adafruit.com/product/5027](https://www.adafruit.com/product/5027)