# IMU

IMUs or inertial measurement units are parts that sense the inertial forces on a robot. They vary depending on sensor, but may commonly include linear and rotational accelleration. They may sometimes include magnetometer to give global compasss facing dir. Frequently temperature is available from these as it affects their sensitivity.

## MPU6050/MPU9250

This is a cheap, small, and moderately precise imu. Commonly available at [Amazon](https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Dindustrial&field-keywords=MPU6050).

MPU9250 offers additional integrated magnetometer.

* Typically uses the I2C interface and can be chained off the default PWM PCA9685 board. This configuration will also provide power.
* MPU6050: Outputs acceleration X, Y, Z, Gyroscope X, Y, Z, and temperature.
* MPU6250: Outputs acceleration X, Y, Z, Gyroscope X, Y, Z, Magnetometer X, Y, Z and temperature.
* Chip built-in 16bit AD converter, 16bit data output
* Gyroscopes range: +/- 250 500 1000 2000 degree/sec
* Acceleration range: ±2 ±4 ±8 ±16g

### Software Setup

Install smbus

* either from package:

``` bash
 sudo apt install python3-smbus
```

* or from source:

```bash
sudo apt-get install i2c-tools libi2c-dev python-dev python3-dev
git clone https://github.com/pimoroni/py-smbus.git
cd py-smbus/library
python setup.py build
sudo python setup.py install
```
For MPU6050: 

Install pip lib for `mpu6050`:

```bash
pip install mpu6050-raspberrypi
```

For MPU9250: 

Install pip lib for `mpu9250-jmdev`:

```bash
pip install mpu9250-jmdev
```

### Configuration
Enable the following configurations to your `myconfig.py`:

``` python
#IMU
HAVE_IMU = True
IMU_SENSOR = 'mpu9250'          # (mpu6050|mpu9250)
IMU_DLP_CONFIG = 3
```
`IMU_SENSOR` can be either `mpu6050` or `mpu9250` based on the sensor you are using.

`IMU_DLP_CONFIG` allows to change the digital lowpass filter settings for your IMU. Lower frequency settings (see below) can filter high frequency noise at the expense of increased latency in IMU sensor data.
Valid settings are from 0 to 6:

- `0` 250Hz
- `1` 184Hz
- `2` 92Hz
- `3` 41Hz
- `4` 20Hz 
- `5` 10Hz
- `6` 5Hz

### Notes on MPU9250
At startup the MPU9250 driver performs calibration to zero accel and gyro bias. Usually the process takes less than 10 seconds, and in that time avoid moving or touching the car.
Please place the car on the ground before starting Donkey.

## Mounting orientation

Donkey expects the IMU readings in the car's frame: `x` points forward, `y` to the left and `z` up. If the IMU is mounted differently (turned, rotated, or upside down), describe how it is mounted with `IMU_MOUNT_ROTATION` in your `myconfig.py`, and the accelerometer, gyroscope and magnetometer readings (and the BNO08x orientation used by the GPS + IMU fusion) are rotated into the car's frame:

``` python
IMU_MOUNT_ROTATION = (0, 0, 180)   # (roll, pitch, yaw) of the IMU's axes relative to the car, in degrees
```

The angles are applied as yaw about `z`, then pitch about the new `y`, then roll about the new `x`. Some common cases:

- `(0, 0, 0)` (default): the IMU's `x` axis points forward and its `z` axis up.
- `(0, 0, 180)`: the IMU's `x` axis points to the back of the car.
- `(0, 0, 90)`: the IMU's `x` axis points to the left of the car.
- `(0, 0, -90)`: the IMU's `x` axis points to the right of the car.
- `(180, 0, 0)`: the IMU is upside down, with its `x` axis pointing forward.

You can also give a 3x3 rotation matrix `R`, with `car_reading = R @ imu_reading`. Its columns are the IMU's `x`, `y` and `z` axes, expressed in the car's frame:

``` python
IMU_MOUNT_ROTATION = [[0, -1, 0],
                      [1,  0, 0],
                      [0,  0, 1]]   # same as (0, 0, 90)
```

To check the setting, look at `imu/accel` and `imu/gyro` in a tub recorded with `HAVE_IMU = True`: while the car stands on a level floor the acceleration is about `(0, 0, 9.8)` m/s², when it speeds up going forward the `x` acceleration is positive, and when it turns left (counter-clockwise, seen from above) the `z` rotation rate is positive. With a BNO08x, `USE_FUSION = True` and `FUSION_DEBUG = True` in the path follow template, the logged fused yaw also increases when the car turns left.
