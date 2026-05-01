# Address Book Management System

## Project Brief
Developed a console-based application to manage contact details using structures and file handling in C. Implemented functionalities for adding, searching, editing, and deleting contact records with data stored persistently in files. Strengthened understanding of data structures, pointers, and file I/O operations while building a user-friendly and efficient system.

## Overview
A command-line address book application written in C that allows users to manage contacts efficiently with persistent storage using CSV files.

## Features
- Add new contacts with name, phone number, and email
- Search contacts by name, phone number, or email
- Edit existing contact information
- Delete contacts from the database
- Save and load contacts from CSV file for persistent storage
- Logging functionality for tracking operations
- User-friendly menu-driven interface

## Project Structure
- `Source/` - Contains all source code files
- `Docs/` - Contains project documentation including SRS, Design, and Test documents

## How to Build
```bash
cd Source
make
```

## How to Run
```bash
./example-abk
```

## Files
- `abk_main.c` - Main program entry point
- `abk_fileops.c` - File operations for CSV handling
- `abk_menus.c` - Menu interface implementation
- `abk_log.c` - Logging functionality
- `abk.h` - Header file with function declarations

## Technologies Used
- **Advanced C** - Structures, Arrays, Pointers, File Handling, String Manipulation
- Dynamic Memory Allocation
- CSV-based Data Processing
- Modular Programming
- GCC Compiler (Linux)

## Key Challenges & Learnings
✓ Managing file operations for adding, updating, and deleting contact records without data loss
✓ Handling dynamic memory and string operations efficiently to avoid segmentation faults
✓ Learned how to design and implement data storage systems with persistent file-based records

## GitHub Repository
https://github.com/Khusboo-REC/project-3
