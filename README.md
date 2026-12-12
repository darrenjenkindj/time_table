# Ex04 Time Table
# Date:6\12\2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table - Darren jenkin P</title>

    <style>
        body {
            background-color: #f0f8ff;
            font-family: Arial, sans-serif;
        }

        h2 {
            text-align: center;
            color: darkblue;
        }

        h3 {
            text-align: center;
            color: #8e44ad;
        }

        .logo {
            text-align: center;
            margin-top: 20px;
        }

        table {
            margin: 20px auto;
            border-collapse: collapse;
            width: 95%;
            background-color: white;
        }

        th, td {
            border: 2px solid black;
            padding: 12px;
            text-align: center;
            font-size: 13px;
        }

        th {
            background-color: #f9e79f;
            color: black;
        }

        .day {
            background-color: #d7bde2;
            font-weight: bold;
        }

        .free {
            background-color: #d5f5e3;
        }

        .lunch {
            background-color: #fadbd8;
            font-weight: bold;
        }

        .mentor {
            background-color: #d6eaf8;
            font-weight: bold;
        }

        .subject {
            background-color: #e8daef;
        }

        .subject-table {
            width: 65%;
        }
    </style>
</head>

<body>

    <div class="logo">
        <img src="tag.jpeg" height="130" width="400">
    </div>

    <h2>SLOT TIME TABLE</h2>
    <h3>Darren jenkin P (26012214)</h3>

    <table>
        <tr>
            <th>DAY</th>
            <th>8:00 - 9:30</th>
            <th>9:30 - 11:15</th>
            <th>11:30 - 12:15</th>
            <th>12:15 - 1:15</th>
            <th>1:15 - 3:00</th>
            <th>3:00 - 4:30</th>
        </tr>

        <tr>
            <th class="day">MONDAY</th>
            <td>FUNDAMENTAL OF WEB APPLICATION</td>
            <td>PYTHON PROGRAMMING</td>
            <td class="mentor">MENTOR MEET</td>
            <td class="lunch">LUNCH</td>
            <td class="free">FREE SLOT</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
            <th class="day">TUESDAY</th>
            <td>FUNDAMENTAL OF WEB APPLICATION</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td class="mentor">MENTOR MEET</td>
            <td class="lunch">LUNCH</td>
            <td>DIGITAL ELECTRONICS</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <th class="day">WEDNESDAY</th>
            <td>DIGITAL ELECTRONICS</td>
            <td class="free">FREE SLOT</td>
            <td class="lunch">LUNCH</td>
            <td class="mentor">MENTOR MEET</td>
            <td class="free">FREE SLOT</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
            <th class="day">THURSDAY</th>
            <td>PYTHON PROGRAMMING</td>
            <td class="free">FREE SLOT</td>
            <td class="mentor">MENTOR MEET</td>
            <td class="lunch">LUNCH</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <th class="day">FRIDAY</th>
            <td>CAREER DEVELOPMENT SKILLS</td>
            <td class="free">FREE SLOT</td>
            <td class="mentor">MENTOR MEET</td>
            <td class="lunch">LUNCH</td>
            <td class="free">FREE SLOT</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
            <th class="day">SATURDAY</th>
            <td>PYTHON PROGRAMMING</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td class="free">FREE SLOT</td>
            <td class="lunch">LUNCH</td>
            <td>FUNDAMENTAL OF WEB APPLICATION</td>
            <td class="free">FREE SLOT</td>
        </tr>

    </table>

    <h3>SUBJECT LIST</h3>

    <table class="subject-table">
        <tr>
            <th>S.NO</th>
            <th>SUBJECT NAME</th>
        </tr>

        <tr>
            <td>1</td>
            <td>PYTHON PROGRAMMING</td>
        </tr>

        <tr>
            <td>2</td>
            <td>FUNDAMENTAL OF WEB APPLICATION</td>
        </tr>

        <tr>
            <td>3</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
            <td>4</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
        </tr>

        <tr>
            <td>5</td>
            <td>DIGITAL ELECTRONICS</td>
        </tr>

        <tr>
            <td>6</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
        </tr>

        <tr>
            <td>7</td>
            <td>CAREER DEVELOPMENT SKILLS</td>
        </tr>
    </table>

</body>
</html>
```
# OUTPUT
<img width="1911" height="602" alt="Screenshot 2026-12-12 085716" src="https://github.com/user-attachments/assets/12871da1-2630-4339-b5a9-68e6e96e6ec0" />
<img width="1902" height="1011" alt="Screenshot 2026-12-12 085723" src="https://github.com/user-attachments/assets/e1d497f0-35df-4833-a47c-d8be1c71f2c3" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
