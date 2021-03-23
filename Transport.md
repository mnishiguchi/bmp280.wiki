## How to read register directly

```elixir
iex> sensor_pid =  Worker.get_state.sensor_pid
#PID<0.1453.0>

iex> transport = :sys.get_state(sensor_pid).transport
%BMP280.Transport{address: 119, i2c: #Reference<0.1762689916.268828681.7359>}
```

```elixir
iex> {:ok, <<res_heat_val, 170, _::2, res_heat_range::2, _::4, 74, rse>>} = BMP280.Transport.read(transport, 0x00, 5)
{:ok, <<50, 170, 22, 74, 19>>}

iex> {res_heat_val, res_heat_range, rse}
{50, 1, 19}
```

```elixir
# @res_heat_val_register 0x00
iex> {:ok, <<res_heat_val>>} = BMP280.Transport.read(transport, 0x00, 1)
{:ok, "2"}

# @res_heat_range_register 0x02
iex> {:ok, <<_::2, res_heat_range::2, _::4>>} = BMP280.Transport.read(transport, 0x02, 1)
{:ok, <<22>>}

# @range_switching_error_register 0x04
iex> {:ok, <<rse>>} = BMP280.Transport.read(transport, 0x04, 1)
{:ok, <<19>>}

iex> {res_heat_val, res_heat_range, rse}
{50, 1, 19}
```

## How to soft reset

```elixir
iex> sensor_pid =  Worker.get_state.sensor_pid
#PID<0.1456.0>

iex> transport = :sys.get_state(sensor_pid).transport
%BMP280.Transport{address: 119, i2c: #Reference<0.2828383112.268828683.4236>}


iex> BMP280.Transport.write(transport, 0xE0, <<0xB6>>)
:ok
```

## How to read calibration from IEx

```elixir
alias BMP280.{BME680Calibration, BME680Comm, Transport}

{:ok, transport} = Transport.open("i2c-1", 0x77)

{:ok, cal_binary} = BME680Comm.read_calibration(transport)
{:ok, calibrarion} = BME680Calibration.from_binary(cal_binary)

{:ok, raw_samples} = BME680Comm.read_raw_samples(transport)
```