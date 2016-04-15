## Outputs 1 and 2

The proper masking needs to be set to write to the AKD digtal outputs, using

```
COEWRITE/4 (1, 0x60FE, 2, 196608)
```

which is currently run in buffer 0 at controller startup. 


### Writing with the controller variables

To write to these outputs, one can use the Inputs/Outputs Manager in _SPiiPlus MMI Application Studio_, or write to the variables `OUT1.16` and `OUT1.17` for outputs 1 and 2, respectively. Set 0 for low and 1 for high.


### Using the `COEWRITE` command

One should be able to use

```
outs.16 = 0
COEWRITE/4 (1, 0x60FE, 1, outs)
```

but this currently doesn't work. It's easier to use the controller variables, however. 


## Emulated encoder output

The table below shows the wiring for using the `turbine_angle` Global Virtual Channel.

| Signal | Pin | L-Com wire | 9401 pin (ctr1) | 9411 pin (ctr1) |
|--------|-----|------------|-----------------|-----------------|
| A+ | 1 | Black | 20 | 6 |
| A- | 2 | Red | N/A | 13 |
| B+ | 4 | Yellow | 23 | 8 |
| B- | 5 | Green | N/A | 15 |
| Z+ | 7 | Violet | N/A | N/A |
| Z- | 8 | Gray | N/A | N/A |
| GND | 3 | Orange | GND | 12 |
| Shield | 6 | Blue | Cable shield | Cable shield |