# Admission System

A desktop application for managing student admissions and records.

## Overview

This Admission System is designed to streamline the student admission process by providing a centralized platform for recording and managing student information, academic records, and enrollment details.

## Features

- Student information management
- Academic records tracking
- Personal details storage (Name, DOB, Gender, Aadhar ID, Contact)
- Parent/Guardian information
- Previous education history
- Subject-wise marks recording
- Stream selection support

## Student Data Fields

The system captures the following information:

### Personal Information

- Name
- Date of Birth
- Gender
- Aadhar ID
- Contact Number
- Address

### Family Details

- Mother's Name
- Father's Name

### Academic Information

- Previous School
- Board
- Stream
- Subject Marks:
  - English
  - Mathematics
  - Science
  - Social Studies
  - Second Language

## Files Structure

```
.
├── Admission System Main.exe    # Main application executable
├── student_records.csv          # Student data storage
├── password-icon.png            # UI asset for password field
├── side-img.png                 # UI asset for application interface
└── README.md                    # This file
```

## Getting Started

### Running the Application

1. Double-click `Admission System Main.exe` to launch the application
2. Follow the on-screen instructions to add or manage student records

### Data Storage

Student records are stored in `student_records.csv`. This file contains all admission data and can be:

- Backed up regularly for data safety
- Imported into spreadsheet applications for analysis
- Used for generating reports

## Data Management

### CSV Format

The student records CSV uses the following column structure:

- Name, Date of Birth, Gender, Aadhar ID, Contact
- Mother, Father
- Previous School, Board, Address
- English Marks, Maths, Maths Marks, Science, Social
- Second Language, Second Language marks, Stream

## System Requirements

- Windows Operating System
- Sufficient storage space for student records

## Security Notes

- Keep the `student_records.csv` file secure as it contains sensitive student information
- Regular backups are recommended
- Ensure proper access controls are in place

## Support

For issues or questions about the Admission System, please contact your system administrator.

## License

[Add your license information here]
