# PPC
**PPC** stands for "Port Periphery Connector" is some kind of a bus

Every device is attached to several ports that can be read or written. Ports are numbered using a machine number representation (mvm allows almost any decimal)

## Some reserved ports:

| ports            | device                                                     |
|------------------|------------------------------------------------------------|
| 0.0-0.99999....  | [mvm](https://github.com/marasm-group/mvm/wiki/MVM-Device) |
| 1.0-1.99999....  | [RAM](https://github.com/marasm-group/mvm/wiki/RAM) |
| 63.0-63.999..... | [Console](https://github.com/marasm-group/mvm-console)     |
| 64.0-64.9999...  | [Tape](https://github.com/marasm-group/tape)               |
| 127.0-127.999... | [VEGA](https://github.com/marasm-group/VEGA)               |