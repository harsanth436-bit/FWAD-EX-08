EX-08 Student Slot Schedule using Bootstrap

AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

DESIGN STEPS:

Step 1:
Clone the repository from GitHub.

Step 2:
Create a Django project.

Step 3:
Create a New App under the Django project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website on localhost.

PROGRAM :
```
<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<div class="container mt-4">

    <div class="text-center bg-primary text-white p-4 rounded">
        <h1>SAVEETHA ENGINEERING COLLEGE</h1>
        <h3>CAMU SCHEDULE</h3>
    </div>

    <h4 class="text-center mt-4">Class Timetable</h4>

    <table class="table table-bordered table-striped text-center mt-3">
        <tr class="table-primary">
            <th>Day</th>
            <th>9:00 - 10:00</th>
            <th>10:00 - 11:00</th>
            <th>11:00 - 12:00</th>
        </tr>

        <tr>
            <td>Monday</td>
            <td>Maths</td>
            <td>Python</td>
            <td>Physics</td>
        </tr>

        <tr>
            <td>Tuesday</td>
            <td>Java</td>
            <td>Maths</td>
            <td>English</td>
        </tr>

        <tr>
            <td>Wednesday</td>
            <td>Python</td>
            <td>Physics</td>
            <td>Java</td>
        </tr>
    </table>

    <div class="alert alert-success text-center mt-4">
        A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
    </div>

</div>

</body>
</html>
```
OUTPUT:

<img width="1247" height="616" alt="Screenshot 2026-12-18 122241" src="https://github.com/user-attachments/assets/204dba46-e538-4ec7-a92e-e11994415f90" />

RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
