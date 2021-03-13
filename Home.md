Welcome to the bmp280 wiki!

## project structure

- Calc
  - a collection of pure functions (ideally)
  - currently `raw_to_measurement` is not pure
- Calibration
  - decode calibration (ideally)
  - raw_to_gas_resistance, heater_resistance_code and heater_duration_code should go somewhere else
- Comm
  - communiation to the device
  - maybe define Comm bahaviour + use Comm
- Measurement
  - represent sensor measurement
  - maybe more measurement relate logic can some here such as Calc.raw_to_measurement
- Transport
  - I2C infra, just a wrapper of Curcuits.I2C