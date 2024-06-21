# Online Library Management System

## Table of Contents

1. [Introduction](#introduction)
2. [Problem Statement](#problem-statement)
3. [Features](#features)
4. [Graph](#graph)
5. [Setup Instructions](#setup-instructions)
6. [Usage](#usage)
7. [Contributing](#contributing)
8. [License](#license)

## Introduction

Welcome to the Online Library Management System wiki. This system is designed to efficiently manage books, borrowers, and book deliveries within a library setting. It uses various data structures and algorithms to ensure smooth operations and fast access to information.

## Problem Statement

The Online Library Management System addresses the following key requirements:

- **Part 1: Borrower Management**
  - Maintain borrower information using a Binary Search Tree (BST).
  - Input data from a file to construct the BST with balanced height.

- **Part 2: Book Delivery**
  - Implement book delivery functionality using graph-based algorithms to find the shortest path.
  - Each group uses a different map configuration for delivery routes.

- **Part 3: Book Management**
  - Manage book data using a specialized data structure with O(1) access time.
  - Handle multiple copies and editions of books efficiently.
  - Implement operations like insert, update, delete, search, issue, return, and overdue book warnings.

## Features

- **Borrower Management:**
  - Add, update, delete borrowers.
  - Search for borrowers by CNIC number.
  
- **Book Management:**
  - Add, update, delete books.
  - Search for books by title, author, or both.
  - Issue and return books, track availability.
  - Send warnings for overdue books.

- **Book Delivery:**
  - Find the shortest path from the library to the borrower's address for book delivery.

## Graph 

![image](https://github.com/BilalSubhani/LibraryManagementSystem-DSA/assets/139504369/69888600-7e5a-4732-a986-f5bb262bd573)

## Setup Instructions

1. **Clone the Repository:**
- git clone https://github.com/your-username/your-repository.git
- cd your-repository

2. **Compile and Run:**
- Compile the main program file.
- Ensure all necessary dependencies are installed (if any).

3. **Input Data:**
- Prepare data files containing borrower information and book details.
- Use the program to read these files and populate the data structures.

## Usage

1. **Starting the Program:**
- Execute the main executable file.
- Follow the on-screen instructions to interact with the system.

2. **Testing:**
- Test different functionalities such as borrower management, book management, and book delivery.
- Verify the correctness and efficiency of operations.

## Contributing

Contributions are welcome! If you want to contribute to improving functionality, optimizing algorithms, or adding new features, please follow these steps:
- Fork the repository.
- Create a new branch (`git checkout -b feature-branch`).
- Make your changes and commit them (`git commit -am 'Add new feature'`).
- Push to the branch (`git push origin feature-branch`).
- Create a new Pull Request.

## Like and Follow

If you find this repository useful, please give it a ⭐️ and follow to stay updated with future improvements!

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

