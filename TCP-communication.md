The program communicates with the TCP worker via a TCP socket.

The IP address that the TCP server listens on is the computer's IP address in the local network. The port is 33000.

If there is more than one network adapter or of there is a port conflict, the IP address and/or the port can be changed by starting the TCP worker program with parameters.

Example:

`MandelCalcTcp.x64.exe ip=192.168.1.11 port=33001`

The calculation task is sent as a string, and the result is a 7-bit encoded array of integers.

## Input string
The format of the string is:

`{W};{H};{Left};{Top};{Scale};{Precision};{Depth};{Smoothing}`

Example: `320;310;0.087658726354235;0.97865872634872634;0.00001345324523453425;1;100;0`

W and H are integer values for the width and height in pixels of the area to calculate.
Left, Top and Scale are decimal values for the coordinates in the complex number plane of the top left pixel and the pixel pitch.

Precision is a number representing the precision of the data type to use for calculation:

* 1 = Single precision (32 bit floating point)
* 2 = Double precision (64 bit floating point)
* 3 = Fixed point (4.120 bit custom data type)

Depth is an integer value for the maximum number of iterations.

Smoothing is a number representing the amount of extra data to calculate to be used for smoothing:

* 0 = No smoothing
* 1 = Double - the horizontal resolution is doubled
* 2 = Quadruple - the horizontal and vertical resolution is doubled

## Data doubling
For smoothing there is extra data calculated. For double smoothing an extra value is calculated that lies half a pixel to the right of each pixel. For quadruple smoohting three extra values are calculated that lie half a pixel to the right, half a pixel below, and half a pixel right and below of each pixel.

In practice you just double the size of an axis of the calculation and half the scale in that axis. For double smoothing the result is twice as wide, and for quadruple smoothing the result is twice as wide and twice as high.

## Output array
The result is sent as a packed array of integers with an offset.

The integers are 32-bit integers packed using 7-bit encoding. That means that the 7 least significant bits of the integer is sent in the first byte, and the 8th bit is used to determine if there is more bytes used for that integer.

The `CalcUtil.cs` file contains the class `ResultWriter` that is used to pack integers into a stream of bytes.

The first integer in the stream is the offset, which is the lowest value found in the result.
The rest of the stream is the integers in the result array subtracted by the offset value. The values are streamed in rows from the top left corner to the bottom right corner.

Example:
The result array is a 2x2 array with the values:

12 10

18 22

The offset value is 10, as that is the lowest value in the array. The stream of integer values are:

10, 2, 0, 8, 12

As all those values fit in 7 bits (value is less than 128), each integer will take up one byte in the byte stream.
