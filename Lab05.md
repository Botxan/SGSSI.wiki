# Programs
## `PoW_first_zero`
Given an input file, obtains an output file that meets the following conditions:
- It starts with exactly the same contents as the input file.
- It then includes an additional line with a sequence of 8 hexadecimal characters (lowercase), followed by a separator, followed by the student's public identifier (two lowercase hexadecimal characters) followed by the sequence 100 (example).
- The SHA-256 digest of the file begins with the hexadecimal character "0".

Usage:
```
./PoW_first_zero <input file> <output file>
```

## `PoW_max_zero_prefix_in_one_minute`
It does exactly the same as the `PoW_first_zero` program and also obtains the SHA-256 digest of the file starting with the longest sequence of 0s that can be obtained in one minute of execution time.

Usage:
```
./PoW_max_zero_prefix_in_one_minute <input file> <output file>
```

## `same_file_and_0_prefix`
Taking as input two text files, it obtains as output the result of checking these two conditions:
- The second of the two input text files starts with exactly the same contents as the first, followed by a line with the characteristics specified for `PoW_first_zero`.
- The SHA-256 digest of the second file in hex version is prefixed with a sequence of 0's

Usage:
```
./same_file_and_0_prefix <input file> <output file>
```