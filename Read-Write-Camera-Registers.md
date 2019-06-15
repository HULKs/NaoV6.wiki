The following article shows how to read and write the camera registers of the [[NaoV6-Camera]]. With these registers it is possible to control all features of the cameras including binning options, white balance, etc. Consult the data sheet linked in [[NaoV6 Camera]] to gather information about what can be done with the camera registers.

## Remarks

- [@HULKs](https://github.com/HULKs) found that reading/writing registers is **not** reliable at all while the camera has not started capturing images yet (`VIDIOC_STREAMON`).
  - Note that one needs to wait some time (we wait 100ms) after `VIDIOC_STREAMON` and before reading/writing the first register.
- Both read- and writeRegister actions seem to only use 8 bit unsigned integers as register values. They are only using 16 bit as data types for some reason.
- The code shown below is tested but not completely evaluated. Feel free to improve :)

## Reading Registers

```c++
  #include <linux/uvcvideo.h>
  #include <sys/ioctl.h>

  // 0x503D is responsible for digitalEffects and default to 255
  const std::uint16_t addr = 0x5001

  // construct the query struct
  uvc_xu_control_query xu_query;
  std::memset(&xu_query, 0, sizeof(xu_query));
  xu_query.unit = 3;
  // selecting register control on the microcontroller?
  xu_query.selector = 0x0e;
  xu_query.query = UVC_SET_CUR;
  xu_query.size = 5;

  // contruct the data block
  std::uint8_t data[5];
  std::memset(data, 0, 5);
  // set flag to "Read"
  data[0] = 0;
  // split 16-bit address into two 8-bit parts
  data[1] = addr >> 8;
  data[2] = addr & 0xff;
  xu_query.data = data;
  if (-1 == ioctl(fd_, UVCIOC_CTRL_QUERY, &xu_query))
  {
    std::cerr << "(ERROR) : UVCIOC_CTRL_QUERY failed: " << std::strerror(errno);
    assert(false);
  }

  // wait for the microcontroller to query the register from the camera
  std::this_thread::sleep_for(std::chrono::milliseconds(500));

  // query the value
  xu_query.query = UVC_GET_CUR;
  if (-1 == ioctl(fd_, UVCIOC_CTRL_QUERY, &xu_query))
  {
    std::cerr << "(ERROR) : UVCIOC_CTRL_QUERY failed: " << std::strerror(errno);
    assert(false);
  }

  // the resulting concatenated value
  std::cout << (std::uint16_t(data[3]) << 8) | std::uint16_t(data[4]) << std::endl;
```

## Writing Registers

```c++
  #include <linux/uvcvideo.h>
  #include <sys/ioctl.h>

  // 0x503D is the register that is responsible for configuring the camera's test pattern. 
  // It defaults to 0.
  const std::uint16_t addr = 0x503D
  // bit 7 is responsible for enabling the test pattern (128dec)
  const std::uint16_t value = 128;

  // construct the query struct
  struct uvc_xu_control_query xu_query;
  std::memset(&xu_query, 0, sizeof(xu_query));
  xu_query.unit = 3;
  // selecting register control on the microcontroller?
  xu_query.selector = 0x0e;
  xu_query.query = UVC_SET_CUR;
  xu_query.size = 5;

  std::uint8_t data[5];
  std::memset(data, 0, 5);
  // set flag to "Write"
  data[0] = 1;
  // split 16-bit address into two 8-bit parts
  data[1] = addr >> 8;
  data[2] = addr & 0xff;
  // split 16-bit value into two 8-bit parts
  data[3] = value >> 8;
  data[4] = value & 0xff;
  xu_query.data = data;
  if (-1 == ioctl(fd_, UVCIOC_CTRL_QUERY, &xu_query))
  {
    std::cerr << "(ERROR) : UVC_SET_CUR failed: " << std::strerror(errno);
    assert(false);
  }
```