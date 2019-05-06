The NaoV6 uses the `OV5640`. Its data sheet can be found [here](https://cdn.sparkfun.com/datasheets/Sensors/LightImaging/OV5640_datasheet.pdf). Its software application can be found [here](http://www.arducam.com/downloads/modules/OV5640/OV5640_Software_app_note_parallel.pdf), you can use HULKs `Read and Write Camera Register` method to replace `read_i2c` `write_i2c` in the application.

[@bhuman](https://github.com/bhuman/) shared some interesting details about the v6 camera over [here](https://spl.robocup.org/wp-content/uploads/downloads/nao-v6-hints.pdf).

## AWB Bias

The HULKs set the register `0x5005`, bit `5` to 0 to get make the image less green-ish. Here is how to read/write registers in general: [[Read Write Camera Registers]]

