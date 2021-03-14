## How to get raw samples in Iex

```elixir
# Get the entire state
iex> :sys.get_state(sensor_pid)

# Get transport
iex> transport = :sys.get_state(sensor_pid).transport

iex> BMP280.BME680Comm.read_raw_samples(transport)
{:ok,
 %{
   gas_r: 554,
   gas_range_r: 12,
   raw_humidity: 12865,
   raw_pressure: 362016,
   raw_temperature: 515279
 }}
```