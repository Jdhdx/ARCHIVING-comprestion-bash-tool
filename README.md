# ARCHIVING & COMPRESSION BASH TOOL

## Overview
This repository contains a Bash tool for archiving and compressing files. It provides users with a simple command line interface to organize and save disk space by efficiently compressing files and directories.

## Features
- **File Archiving**: Combine multiple files into a single archive to simplify storage and management.
- **Compression**: Reduce file size utilizing various algorithms (e.g., gzip, bzip2).
- **Directory Support**: Easily archive and compress entire directories.
- **Customizable Options**: Users can specify output formats and compression levels.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Jdhdx/ARCHIVING-comprestion-bash-tool.git](https://github.com/Jdhdx/ARCHIVING-comprestion-bash-tool.git
   cd ARCHIVING-comprestion-bash-tool
   ```
2. Give execution permission to the script:
   ```bash
   chmod +x compress_tool.sh
   ```

## Usage
### Archiving Files
To archive files, run:
```bash
./compress_tool.sh archive file1.txt file2.txt
```
### Compressing Files
To compress a file, run:
```bash
./compress_tool.sh compress filename.txt
```
### Archiving and Compressing Directories
To archive and compress a directory, run:
```bash
./compress_tool.sh compress-directory my_directory/
```

## Options
- `-o, --output` : Specify output file name.
- `-f, --format` : Specify the compression format (gzip, bzip2).
- `-h, --help` : Display help information.

## Examples
- Compressing a single file:
```bash
./compress_tool.sh compress example.txt -o example.gz
```
- Archiving multiple files:
```bash
./compress_tool.sh archive file1.txt file2.txt -o archive.tar
```

## Contributing
Contributions are welcome! Please submit a pull request for any improvements or additional features.

## License
This project is licensed under the MIT License. See the LICENSE file for more information.

---
