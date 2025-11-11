📘 README.md — FAT32 Directory Listing (Operating Systems TP)
🧩 Project Overview

This project is part of the Operating Systems laboratory (TP - Systèmes d’Exploitation, 1CS ESI).
It implements a C program that lists the contents of a FAT32 partition, including all files and directories in its root and subdirectories, directly by reading binary sectors from the physical storage device.

It demonstrates low-level access to disk data structures and manipulation of FAT32 filesystem components such as the MBR, boot sector, FAT tables, and directory entries.

🎯 Objectives

The goal of this lab is to:

Understand the structure and organization of FAT32 partitions.

Practice binary file I/O in C (fopen, fread, fseek, etc.).

Learn how to parse:

The MBR (Master Boot Record).

The Boot Sector of FAT32.

The Directory Entries.

The FAT (File Allocation Table) links between clusters.

Display the entire file/directory hierarchy with key information:

Short name (8.3 format)

Type (file or directory)

Size (in sectors and kilobytes)

First cluster number

LBA address of the first cluster

Parent directory name

🧠 Key Concepts

Little Endian conversion: All numeric values in FAT32 structures are stored in little endian order and must be converted properly.

Cluster navigation: Directories and files are stored in chains of clusters. The FAT table links each cluster to the next.

Recursive traversal: Subdirectories are processed recursively to display the full tree structure.

Sector addressing: The program computes LBA (Logical Block Addressing) to locate data clusters on disk.

⚙️ Features

✅ Reads the Master Boot Record to identify FAT32 partitions
✅ Parses and interprets the Boot Sector
✅ Displays file entries and directory entries in a tabular format
✅ Recursively explores subdirectories
✅ Shows file size, type, and cluster addresses
✅ Uses binary access to /dev/sdX (raw disk)

🖥️ Example Output
********************** Liste des fichiers/répertoires de la partition **********************

|---------------|--------|-------------------------|-----------------|----------------------|-----------------------------|--------------------------------|
| Nom           | Type   | Taille en secteurs      | Taille en Ko    | Premier cluster      | LBA Premier Cluster         | Nom du répertoire père         |
|---------------|--------|-------------------------|-----------------|----------------------|-----------------------------|--------------------------------|
| FILE1   TXT   |  FILE  |         8               |       4.000     |          5           |             32512           | ROOT                           |
| DOCS          |  DIR   |         0               |       0.000     |          7           |             33280           | ROOT                           |
| README  TXT   |  FILE  |         4               |       2.000     |          8           |             34048           | DOCS                           |
|---------------|--------|-------------------------|-----------------|----------------------|-----------------------------|--------------------------------|

🧪 How to Run

⚠️ Warning: This program reads directly from a raw disk device.
Make sure to use a test USB flash drive formatted in FAT32, and not your main system drive!

Compile the program:

gcc -o fat32_reader main.c


Run it with root privileges (Linux):

sudo ./fat32_reader


The program reads from /dev/sda by default.
If your flash drive is mounted as /dev/sdb, modify the line:

flashdisk = fopen("/dev/sda", "rb");


→ Replace it with:

flashdisk = fopen("/dev/sdb", "rb");


You’ll see a formatted table of all files and folders.

🧰 Technical Details

Language: C (standard C99)

Platform: Linux

Main system calls:

fopen(), fread(), fseek(), fclose()

Core structures:

MBR — Master Boot Record

sboot — Boot Sector of FAT32

DirEntry — Directory Entry structure

Important functions:

readUint16() / readUint32() → endian conversion

extractShortName() → builds file name in 8.3 format

readNextCluster() → reads next cluster number from FAT

processDirectory() → recursive directory listing