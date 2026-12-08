# Ex08 CAMU Schedule using Bootstrap
## Date:08.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
slots.html
<html>
    <head>
        <title>SLOT TIMETABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <caption><h1>ARVIND R S-(26017022Z)</h1></caption>
        <table class="table table-bordered">
            <tr class="bg-primary">
                <th>DAY/TIME</th>
                <th>MONDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THRUSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>
            <tr class="bg-warning">
                <th >8:00AM-9:30AM</th>
                <td >FREE SLOT</td>
                <td>MATHS</td>
                <td >MATHS</td>
                <td >PYTHON</td>
                <td >MATHS</td>
                <td >FREE SLOT</td>
            </tr>
            <tr class="bg-info">
                <th >9:45AM-11:15AM</th>
                <td >PYTHON</td>
                <td >WEB</td>
                <td >FREE SLOT</td>
                <td>FREE SLOT</td>
                <td >WEB</td>
                <td >CDS</td>
            </tr>
            <tr class="bg-warning">
                <th >11:30AM=12:15PM</th>
                <td >FREE SLOT</td>
                <td >FREE SLOT</td>
                <td >FREE SLOT</td>
                <td >FREE SLOT</td>
                <td >FREE SLOT</td>
                <td >MENTOR MEET</td>
            </tr>
            <tr class="bg-info">
                <th >12:15PM-1:00PM</th>
                <td >MENTOR MEET</td>
                <td >FREE SLOT</td>
                <td >MENTOR MEET</td>
                <td >FREE SLOT</td>
                <td >FREE SLOT</td>
                <td >FREE SLOT</td>
            </tr>
            <tr class="bg-warning">
                <th >1:15PM-2:45PM</th>
                <td >WEB</td>
                <td >DIGITAL</td>
                <td >FREE SLOT</td>
                <td >EDM</td>
                <td >FREE SLOT</td>
                <td >DIGITAL</td>
            </tr>
            <tr class="bg-info">
                <th >3:00PM-4:30PM</th>
                <td >FREE SLOT</td>
                <td >PYTHON</td>
                <td >EDM</td>
                <td>FREE SLOT</td>
                <td>B EEE</td>
                <td>FREE SLOT</td>
            </tr>
        </table>
        <br>
        <table class="table table-bordered">
            <tr class="bg-primary">
                <th>S.NO</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
            <tr class="bg-danger">
                <td>1</td>
                <td>19AI301</td>
                <td>PYTHON PROGRAMMING(PYTHON)</td>
            </tr>
            <tr class="bg-success">
                <td>2</td>
                <td>19AI414</td>
                <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT(WEB)</td>
            </tr>
            <tr class="bg-danger">
                <td>3</td>
                <td>19MA220</td>
                <td>MATHEMATICS FOR ARTIFICIAL INTELLIGENCE(MATHS)</td>
            </tr>
            <tr class="bg-success">
                <td>4</td>
                <td>19AI302</td>
                <td>ENGINEERING DESIGN AND MODELLING(EDM)</td>
            </tr>
            <tr class="bg-danger"> 
                <td>5</td>
                <td>19EE404</td>
                <td>DIGITAL ELECTRONICS(DIGITAL)</td>
            </tr>
            <tr class="bg-success">
                <td>6</td>
                <td>19EY708</td>
                <td>CARRER DEVELOPMENT SKILLS(CDS)</td>
            </tr>
            <tr class="bg-danger">
                <td>7</td>
                <td>19EE305</td>
                <td>BASIC ELECTRICAL,ELECTRONICS AND MEASUREMENT ENGINEERING(B EEE)</td>
            </tr>
        </table>
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
