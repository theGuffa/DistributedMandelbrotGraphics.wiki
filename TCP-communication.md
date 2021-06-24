The program communicated with the TCP worker via a TCP socket.

The calculation task is sent as a string, and the result is a 7-bit encoded array of integers.

## Input string
The format of the string is:

{W};{H};{Left};{Top};{Scale};{Precision};{Depth};{Smoothing}

W and H are integer values for the width and height in pixels of the area to calculate.
Left, Top and Scale are decimal values for the coordinates in the complex number plane of the top left pixel and the pixel pitch.

Precision is a number representing the precision of the data type to use for calculation:

1 = Single precision (32 bit floating point)
2 = Double precision (64 bit floating point)
3 = Fixed point (4.120 bit custom data type)

Depth is an integer value for the maximum number of iterations.

Smoothing is a number representing the amount of extra data to calculate to be used for smoothing:

0 = No smoothing
1 = Double - the horizontal resolution is doubled
2 = Quadruple - the horizontal and vertical resolution is doubled

## Output array
The result is sent as a packed array of integers with an offset.

The integers are 32-bit integers packed using 7-bit encoding. That means that the 7 least significant bits of the integer is sent in the first byte, and the 8th bit is used to determine if there is more bytes used for that integer.

The CalcUtil.cs file contains the class ResultWriter that is used to pack integers into a stream of bytes.

The first integer in the stream is the offset, which is the lowest value found in the result.
The rest of the stream is the integers in the result array subtracted by the offset value. The values are streamed in rows from the top left corner to the bottom right corner.

Example:
The result array is a 2x2 array with the values:

12 10
18 22

The offset value is 10, as that is the lowest value in the array. The stream of integer values are:

10, 2, 0, 8, 12

As all those values fit in 7 bits (value is less than 128), each integer will take up one byte in the byte stream.
