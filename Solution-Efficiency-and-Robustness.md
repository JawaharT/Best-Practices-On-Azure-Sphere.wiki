```c
#include <stdio.h> 

int end_integer_input(){ 
    static int number;

    // Use this for testing purposes
    // printf("Enter a Number for Fibonacci Sequence: "); 
    // scanf("%d", number);
    
    // For embedded systems, equivalent to keypad entry here
    number = 10;
    return (int)number; 
} 

void generate_sequence(int end_pos){ 
    int fib_sequence[end_pos]; 
    fib_sequence[0] = 0; 
    printf("%d ", 0); 
    if (end_pos >= 2){ 
        fib_sequence[1] = 1; 
        printf("%d ", 1); 
        for(int index = 0; index < end_pos-2; index++){ 
            int next_number = fib_sequence[index] + fib_sequence[index+1]; 
            printf("%d ", next_number); 
            fib_sequence[index+2] = next_number; 
        } 
    } 
}

int main(){ 
    generate_sequence(end_integer_input()); 
    return 0; 
}
```

This is an overview of the issues that have been solved: 

generate_sequence:
- end_pos argument and fib_sequence array declarations contain unnecessary pointers
- end_pos should be greater than or equal to 2 to start the addition process 
- The first two elements inside fib_sequence is always constant at zero and one, so the loop should only count the size of fib_sequence-2 
- Add the next_number of the sequence to the end of the loop, which is defined as two places from the current index number

This is the output displayed once the program begins with stdin as 3 and 10 respectively on a desktop console. However, on an embedded system it would be ideal to display for example on an LED scrolling display.

Output when given 3 as input:
```console
0 1 1
```

Output when given 10 as input:
```console
0 1 1 2 3 5 8 13 21 34 
```

Of course, this is not a complete solution as data is completely validated, this will come in another section soon.

Solution to exercise 2:

```c
do {
    // Read the calibration values
    lsm6dso_gy_flag_data_ready_get(&dev_ctx, &reg);
    if (reg){
        // Task 1: Read angular rate field data to use for calibration
	memset(data_raw_angular_rate.u8bit, 0x00, 3 * sizeof(int16_t));
	lsm6dso_angular_rate_raw_get(&dev_ctx, raw_angular_rate_calibration.u8bit);
     }

     // Read the angular data rate again and verify that after applying the calibration
     lsm6dso_gy_flag_data_ready_get(&dev_ctx, &reg);

     if (reg){
	// Read angular rate
	memset(data_raw_angular_rate.u8bit, 0x00, 3 * sizeof(int16_t));
	lsm6dso_angular_rate_raw_get(&dev_ctx, data_raw_angular_rate.u8bit);

	// Before we store the mdps values subtract the calibration data.
	angular_rate_dps[0] = lsm6dso_from_fs2000_to_mdps(data_raw_angular_rate.i16bit[0] - raw_angular_rate_calibration.i16bit[0]);
	angular_rate_dps[1] = lsm6dso_from_fs2000_to_mdps(data_raw_angular_rate.i16bit[1] - raw_angular_rate_calibration.i16bit[1]);
	angular_rate_dps[2] = lsm6dso_from_fs2000_to_mdps(data_raw_angular_rate.i16bit[2] - raw_angular_rate_calibration.i16bit[2]);
    }
		
    // Task 2: If the angular values after applying the offset are not 0.7 or less, then do perform again!
} while ((angular_rate_dps[0] >= 0.7f) && (angular_rate_dps[1] >= 0.7f) && (angular_rate_dps[2] >= 0.7f));
```

This is an overview of the issues that have been solved: 
- The first task of reading the angular rate involves using memset, to set a section of memory with the size of three times int16 to store the raw data from the onboard gyroscope, the next line returns the sensor data in 16-bit word in two’s complement which is then stored in the previous memset for calibration purposes
- The second task involves completing the while case, making sure to correctly validate all three axes of rotation and that 0.7 is the minimum, if not then the angular rates are calculated again, in a later section you will understand the importance of data validation as purpose of this task