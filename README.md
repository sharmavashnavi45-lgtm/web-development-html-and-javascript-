# web-development-html-and-javascript-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Student Profile</title>
    <style>
        /* Background color, font family, text color, and alignment */
        body {
            background-color: #f4f7fb;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #1e293b;
            text-align: center;
            margin: 30px;
        }

        /* Padding and border on image */
        img {
            padding: 6px;
            border: 3px solid #2563eb;
            border-radius: 10px;
            background-color: #ffffff;
        }

        ul, ol {
            display: inline-block;
            text-align: left;
        }

        /* Table borders and styling */
        table {
            margin: 15px auto;
            border-collapse: collapse;
            background-color: #ffffff;
            width: 70%;
        }

        caption {
            font-weight: bold;
            margin-bottom: 10px;
            font-size: 18px;
        }

        th, td {
            border: 1px solid #64748b;
            padding: 10px 16px;
        }

        th {
            background-color: #2563eb;
            color: #ffffff;
        }
    </style>
</head>
<body>

    <h1>Vaishnavi Sharma</h1>
    <p>
        I am a Computer Science student passionate about web development, Linux workflows, and building practical software projects.
    </p>

    <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=300" alt="Profile picture of Vaishnavi Sharma" width="180">

    <br><br>

    <a href="https://www.krmangalam.edu.in" target="_blank">Visit My College Website</a>

    <h2>My Hobbies</h2>
    <ul>
        <li>Coding and building mini web projects</li>
        <li>Reading tech blogs</li>
        <li>Listening to music</li>
        <li>Sketching</li>
    </ul>

    <h2>Top Three Subjects</h2>
    <ol>
        <li>Web Technologies</li>
        <li>Data Structures and Algorithms</li>
        <li>Operating Systems</li>
    </ol>

    <h2>Weekly Timetable</h2>
    <table>
        <caption>Weekly Class Schedule</caption>
        <tr>
            <th>Day</th>
            <th>Subject</th>
            <th>Time</th>
        </tr>
        <tr>
            <td>Monday</td>
            <td>Web Technologies</td>
            <td>10:00 AM - 11:30 AM</td>
        </tr>
        <tr>
            <td>Tuesday</td>
            <td>Data Structures</td>
            <td>11:30 AM - 01:00 PM</td>
        </tr>
        <tr>
            <td>Wednesday</td>
            <td>Operating Systems</td>
            <td>09:30 AM - 11:00 AM</td>
        </tr>
        <tr>
            <td>Thursday</td>
            <td>Database Systems</td>
            <td>02:00 PM - 03:30 PM</td>
        </tr>
    </table>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Result Calculator</title>
</head>
<body>
    <h2>Student Result Calculator</h2>
    <p>Check the alert box or open the browser console (F12) to see the output.</p>

    <script src="basic.js"></script>
</body>
</html>


// (a) Student name and marks in three subjects (out of 100)
let studentName = "Vaishnavi Sharma";
let sub1 = 85;
let sub2 = 78;
let sub3 = 82;

// (b) Total marks and percentage using arithmetic operators
let totalMarks = sub1 + sub2 + sub3;
let percentage = (totalMarks / 300) * 100;

// (c) Grade calculation using if / else if / else
let grade;
if (percentage >= 75) {
    grade = "A";
} else if (percentage >= 60) {
    grade = "B";
} else if (percentage >= 40) {
    grade = "C";
} else {
    grade = "Fail";
}

// (d) Scholarship eligibility using comparison and logical (&&) operators
let scholarshipStatus;
if (percentage > 80 && sub1 > 60 && sub2 > 60 && sub3 > 60) {
    scholarshipStatus = "Eligible for scholarship";
} else {
    scholarshipStatus = "Not eligible for scholarship";
}

// (e) For loop to print even numbers from 1 to 20 and their sum using % operator
let evenNumbers = [];
let evenSum = 0;

for (let i = 1; i <= 20; i++) {
    if (i % 2 === 0) {
        evenNumbers.push(i);
        evenSum += i;
    }
}

let outputMessage =
    "Student Name: " + studentName + "\n" +
    "Marks: " + sub1 + ", " + sub2 + ", " + sub3 + "\n" +
    "Total Marks: " + totalMarks + " / 300\n" +
    "Percentage: " + percentage.toFixed(2) + "%\n" +
    "Grade: " + grade + "\n" +
    "Scholarship Status: " + scholarshipStatus + "\n\n" +
    "Even Numbers (1 to 20): " + evenNumbers.join(", ") + "\n" +
    "Sum of Even Numbers: " + evenSum;

console.log(outputMessage);
alert(outputMessage);
