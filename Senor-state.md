
```elixir
iex> :sys.get_state(sensor_pid)
%BMP280.State{
  calibration: %{
    par_gh1: -35,
    par_gh2: -6416,
    par_gh3: 18,
    par_h1: 612,
    par_h2: 1040,
    par_h3: 0,
    par_h4: 45,
    par_h5: 20,
    par_h6: 120,
    par_h7: -100,
    par_p1: 35064,
    par_p10: 30,
    par_p2: -10360,
    par_p3: 88,
    par_p4: 7700,
    par_p5: -75,
    par_p6: 30,
    par_p7: 18,
    par_p8: 307,
    par_p9: -3806,
    par_t1: 26135,
    par_t2: 26520,
    par_t3: 3,
    range_switching_error: 19,
    res_heat_range: 1,
    res_heat_val: 50,
    type: :bme680
  },
  last_measurement: %BMP280.Measurement{
    altitude_m: -106.69091065264789,
    dew_point_c: 0.19298988695808175,
    gas_resistance_ohms: 1812.2222850067947,
    humidity_rh: 14.128552805060892,
    pressure_pa: 101271.23622555916,
    temperature_c: 30.60048546478847,
    timestamp_ms: 309693
  },
  sea_level_pa: 100000,
  sensor_module: BMP280.BME680Sensor,
  sensor_type: :bme680,
  transport: %BMP280.Transport{
    address: 119,
    i2c: #Reference<0.416449577.268828681.5835>
  }
}
```