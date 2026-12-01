# Ex03 Time Table
## Date:30/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
'''
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Slot Time Table</title>
         <style>
            body {
                background-color: #fff8f0;
                font-family: Arial, sans-serif;
            }

            h2 {
                color: #7a3e1d;
            }

            table {
                border-collapse: collapse;
                border-color: #c46a3a;
            }

            th, td {
                border: 2px solid #e0a97c;
            }

            /* First row (header) */
            th {
                background-color: #d9622b;
                color: #ffffff;
            }

            /* First column (day names / S.No) */
            tr td:first-child {
                background-color: #f4a261;
                color: #5a2a0c;
            }

            /* Remaining cells */
            tr td:not(:first-child) {
                background-color: #fde7d0;
                color: #5a2a0c;
            }

            /* Lunch cell */
            td[rowspan] {
                background-color: #f6c28b !important;
            }
        </style>
    </head>
    <body>
    <center>
    <img src="/static/logo.png" height="100" width="540">
    </center>
        <h2 align="center">SLOT TIME TABLE - SIVA R(26017539)</h2>
        
        <table border="2" width="750" align="center" cellspacing="2" cellpadding="5">
            <tr>
                <th width="125" align="center">Day / Time</th>
                <th width="125" align="center">8:00 - 10:00</th>
                <th width="125" align="center">10:00 - 12:00</th>
                <th width="125" align="center">12:00 - 1:00</th>
                <th width="125" align="center">1:00 - 3:00</th>
                <th width="125" align="center">3:00 - 5:00</th>
            </tr>
            <tr>
                <td width="125" align="center"><b>MONDAY</b></td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">FWAD</td>
                <td width="125" align="center" rowspan="6"><b>L<br>U<br>N<br>C<br>H</b></td>
                <td width="125" align="center">DBMS</td>
                <td width="125" align="center">FREE SLOT</td>
            </tr>
            <tr>
                <td width="125" align="center"><b>TUESDAY</b></td>
                <td width="125" align="center">OS</td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">CN</td>
                <td width="125" align="center">FWAD</td>
            </tr>
            <tr>
                <td width="125" align="center"><b>WEDNESDAY</b></td>
                <td width="125" align="center">DBMS</td>
                <td width="125" align="center">OS</td>
                <td width="125" align="center">MENTOR MEET</td>
                <td width="125" align="center">FREE SLOT</td>
            </tr>
            <tr>
                <td width="125" align="center"><b>THURSDAY</b></td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">CN</td>
                <td width="125" align="center">FWAD</td>
                <td width="125" align="center">FREE SLOT</td>
            </tr>
            <tr>
                <td width="125" align="center"><b>FRIDAY</b></td>
                <td width="125" align="center">OS</td>
                <td width="125" align="center">DBMS</td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">CN</td>
            </tr>
            <tr>
                <td width="125" align="center"><b>SATURDAY</b></td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">FREE SLOT</td>
                <td width="125" align="center">FREE SLOT</td>
            </tr>
        </table>

        <br>

        <table border="2" width="750" align="center" cellspacing="2" cellpadding="5">
            <tr>
                <th width="100" align="center">S.No</th>
                <th width="200" align="center">Subject Code</th>
                <th width="450" align="center">Subject Name</th>
            </tr>
            <tr>
                <td width="100" align="center">1.</td>
                <td width="200" align="center">19AI414</td>
                <td width="450" align="center">Fundamentals of Web Application Development</td>
            </tr>
            <tr>
                <td width="100" align="center">2.</td>
                <td width="200" align="center">19CS404</td>
                <td width="450" align="center">Database Management Systems</td>
            </tr>
            <tr>
                <td width="100" align="center">3.</td>
                <td width="200" align="center">19CS405</td>
                <td width="450" align="center">Operating Systems</td>
            </tr>
            <tr>
                <td width="100" align="center">4.</td>
                <td width="200" align="center">19CS406</td>
                <td width="450" align="center">Computer Networks</td>
            </tr>
       cd </table>
    </body>
</html>
'''
git
## OUTPUT
![alt text](<Screenshot 2026-12-01 192018.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
