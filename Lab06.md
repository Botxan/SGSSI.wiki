# Programs
## `best_block_by_lottery`
Taking as input a text file (with the shape that characterizes the candidates of our blockchain, [example](https://drive.google.com/file/d/1JXMV75nqJEpuzzRYwpeCAVVVT3SbQt9n/view)) and a directory containing text files ([example](https://drive.google.com/drive/folders/1_ZhO0PpzGhOWpLmeLsIYZPVOJEOcgQ5m)), it displays the information about the candidates that meet the specifications of the program [same_file_and_0_prefix](https://github.com/Botxan/SGSSI/wiki/Lab05#same_file_and_0_prefix), and then chooses the winning candidate by drawing lots. The number of numbers that each candidate has in the lottery is calculated based on the length of the 0's prefix that each one calculated, and the ehuskoins that each one has indicated as coinbase.

Usage:
```
./best_block_by_lottery <block_file> <directory_with_candidates>
```

## `best_block_by_smallest_prefix`
Taking as input a text file (with the form that characterizes the candidates of our blockchain, [example](https://drive.google.com/file/d/1JXMV75nqJEpuzzRYwpeCAVVVT3SbQt9n/view)) and a directory containing text files ([example](https://drive.google.com/drive/folders/1_ZhO0PpzGhOWpLmeLsIYZPVOJEOcgQ5m)), obtains as output:
- The list of files contained in the directory that meet (with respect to the input file) the conditions set in the [same_file_and_0_prefix](https://github.com/Botxan/SGSSI/wiki/Lab05#same_file_and_0_prefix) of Lab05. Each file must have associated to it the length of the 0's prefix of its SHA-256 digest.
- The file, from among those contained in the directory and meeting the marked conditions, whose SHA-256 digest begins with the longest sequence of 0's. In case of a tie, it will choose the first one it has encountered.

Usage:
```
./best_block_by_smallest_prefix <block_file> <directory_with_candidates>
```