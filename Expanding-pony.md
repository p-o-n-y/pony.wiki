Pony is an open-sourse platform, so you can easily expand the sourse code if you want to. Most likely, you'll want to expand the bus in some way or add an extra function.

### Function
Write a function in pony.c, and if you want to use it outside the library, add the function's signature to pony.h.

### Bus
Simplest case is adding a variable to pony or any of its subparts (such as imu, gnss, gps, sol, glo and so on). Service data (which you probably don't need) goes to pony_core, navigational data (which you are more likely to need) goes to the rest of pony. If you have an array of constant length, use constant arrays, if you don't know for sure what the length will be, use a pointer and a variable for storing array length (basically, don't `double* quaternion; q_len = 4;` because quaternions have constant length). For navigational data, consider keeping a validity flag. In pony.c, in the function initialising the part the new variaqble belongs to, initialise the variable. Most commonly, with a 0 (measurements and calculations), a particular value you need (constants) or NULL (pointers).