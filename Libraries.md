```elixir
# C-based
with {:ok, pid} <- Bme680.start_link(i2c_address: 0x77), do: Bme680.measure(pid)

{:ok, pid} = Bme680.start_link(i2c_address: 0x77)
Bme680.measure(pid)
```

```
# Elixir-based
with {:ok, sensor} <- BMP280.start_link(bus_name: "i2c-1", bus_address: 0x77), do: BMP280.read(sensor)

{:ok, sensor} = BMP280.start_link(bus_name: "i2c-1", bus_address: 0x77)
BMP280.force_altitude(sensor, 100)
BMP280.measure(sensor)
```