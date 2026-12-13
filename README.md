
# 🔐 Image Steganography Using C

## 📌 Project Overview

Image Steganography is a C programming project that implements the Least Significant Bit (LSB) technique to hide secret file data inside a BMP image without making noticeable changes to the original image.

The project provides encoding and decoding functionalities to securely embed secret information into an image and retrieve the original data whenever required.

During encoding, the secret file is converted into binary data and embedded into the least significant bits of the cover image bytes. During decoding, the embedded bits are extracted and reconstructed to recover the original secret file.

## ⚙️ Key Features

• Encoding: Hides secret file data inside a BMP cover image using the LSB technique.

• Decoding: Extracts hidden data from the stego image and reconstructs the original secret file.

• Magic String Validation: Uses a predefined magic string to identify and verify whether the image contains hidden data.

• File Extension Encoding: Stores the secret file extension to identify the original file format during decoding.

• File Size Encoding: Encodes the secret file size to determine the exact amount of hidden data to extract.

• Image Header Preservation: Preserves the original BMP header while generating the stego image.

• Binary File Handling: Uses binary file operations to read, write, encode, and decode image and secret file data.

• Command-Line Operations: Supports separate encoding and decoding operations through command-line arguments.

## 🛠️ Technical Implementation

The project is implemented using modular programming principles, separating encoding and decoding operations into dedicated source files.

### Encoding Process

• Opens the cover image and secret file in binary read mode.

• Copies the BMP header from the original cover image to the output stego image.

• Encodes the magic string to identify the hidden data.

• Encodes the secret file extension size and extension.

• Encodes the secret file size.

• Reads secret file data byte by byte and embeds each bit into the LSB of consecutive image bytes.

• Generates the final stego image containing the hidden information.

### Decoding Process

• Opens the stego image in binary read mode.

• Skips the 54-byte BMP header.

• Extracts and validates the magic string.

• Retrieves the secret file extension size and extension.

• Extracts the original secret file size.

• Reads the embedded LSB values and reconstructs the original secret file data.

• Writes the extracted data into the output file using binary file operations.

## 💡 Concepts Applied

• C Programming Fundamentals

• Functions and Modular Programming

• Structures and Pointers

• Bitwise Operators

• Bit Manipulation

• Least Significant Bit (LSB) Technique

• File Handling (Binary Read and Write Operations)

• Command-Line Arguments

• String Manipulation

• Encoding and Decoding Techniques

## 💻 Technology Stack

• Programming Language: C

• Compiler: GCC

• Development Environment: Linux

• Version Control: Git and GitHub

## 🎯 Learning Outcomes

Developing this project provided practical experience in applying C programming concepts to image steganography.

It strengthened my understanding of bitwise operations, bit manipulation, binary file handling, pointers, and modular programming.

Implementing the LSB technique helped me understand how individual bits can be manipulated to embed and retrieve information within image data.

The project also provided hands-on experience in working with command-line arguments, handling binary files, and implementing encoding and decoding algorithms.

## 👤 Author

Kavya

• GitHub: https://github.com/Kavya-0703

• Project: Image Steganography Using C

• Programming Language: C
