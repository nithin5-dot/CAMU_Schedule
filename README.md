# Ex08 CAMU Schedule using Bootstrap
## Date:11-12-2026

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap 5 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navbar -->
    <nav class="navbar navbar-dark bg-dark py-2 shadow">
        <div class="container">
            <a class="navbar-brand fw-bold fs-4" href="#">
                📚 CAMU Schedule
            </a>
            <span class="badge bg-warning text-dark">STUDENT TIMETABLE</span>
        </div>
    </nav>

    <!-- Header -->
    <div class="container mt-3 mb-2">
        <div class="bg-primary text-white text-center rounded-4 shadow p-3">
            <h2 class="fw-bold mb-1">🎓 My Class Timetable</h2>
            <p class="mb-0">Plan Your Day, Build Your Future!</p>
        </div>
    </div>

    <!-- Summary Cards -->
    <div class="container mb-2">
        <div class="row g-2 text-center">

            <div class="col-4">
                <div class="card border-0 shadow-sm bg-info-subtle">
                    <div class="card-body py-2">
                        <h6 class="mb-1">🕘 Starts</h6>
                        <h5 class="text-primary fw-bold mb-0">9:00 AM</h5>
                    </div>
                </div>
            </div>

            <div class="col-4">
                <div class="card border-0 shadow-sm bg-warning-subtle">
                    <div class="card-body py-2">
                        <h6 class="mb-1">🍽️ Lunch</h6>
                        <h5 class="text-warning-emphasis fw-bold mb-0">1.5 Hours</h5>
                    </div>
                </div>
            </div>

            <div class="col-4">
                <div class="card border-0 shadow-sm bg-success-subtle">
                    <div class="card-body py-2">
                        <h6 class="mb-1">🏁 Ends</h6>
                        <h5 class="text-success fw-bold mb-0">4:30 PM</h5>
                    </div>
                </div>
            </div>

        </div>
    </div>

    <!-- Weekly Timetable -->
    <div class="container mb-2">
        <div class="card border-0 shadow rounded-3">

            <div class="card-header bg-dark text-white text-center py-2">
                <h5 class="fw-bold mb-0">📅 Weekly Class Schedule</h5>
            </div>

            <div class="card-body p-2">
                <div class="table-responsive">

                    <table class="table table-sm table-bordered table-striped table-hover text-center align-middle small mb-0">

                        <thead class="table-dark">
                            <tr>
                                <th>Day</th>
                                <th>9-10</th>
                                <th>10-11</th>
                                <th>11-11:15</th>
                                <th>11:15-12:15</th>
                                <th>12:15-1</th>
                                <th>1-2:30</th>
                                <th>2:30-3:30</th>
                                <th>3:30-3:45</th>
                                <th>3:45-4:30</th>
                            </tr>
                        </thead>

                        <tbody>

                            <tr>
                                <th class="table-primary">Monday</th>
                                <td class="table-info">Fundamentals of Web Application Development</td>
                                <td class="table-success">HTML & CSS</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-danger">JavaScript</td>
                                <td class="table-info">Python</td>
                                <td class="table-success fw-bold">🍽️ Lunch</td>
                                <td class="table-primary">Web Lab</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-danger">Programming</td>
                            </tr>

                            <tr>
                                <th class="table-primary">Tuesday</th>
                                <td class="table-success">HTML5</td>
                                <td class="table-info">CSS3 & Bootstrap</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-primary">Fundamentals of Web Application Development</td>
                                <td class="table-danger">Java</td>
                                <td class="table-success fw-bold">🍽️ Lunch</td>
                                <td class="table-info">JavaScript Lab</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-primary">DBMS</td>
                            </tr>

                            <tr>
                                <th class="table-primary">Wednesday</th>
                                <td class="table-danger">Python</td>
                                <td class="table-info">Web Technologies</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-primary">Fundamentals of Web Application Development</td>
                                <td class="table-success">HTML & CSS</td>
                                <td class="table-success fw-bold">🍽️ Lunch</td>
                                <td class="table-info">Web Design Lab</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-danger">Problem Solving</td>
                            </tr>

                            <tr>
                                <th class="table-primary">Thursday</th>
                                <td class="table-danger">Java</td>
                                <td class="table-success">JavaScript</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-info">Bootstrap</td>
                                <td class="table-primary">Python</td>
                                <td class="table-success fw-bold">🍽️ Lunch</td>
                                <td class="table-danger">Programming Lab</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-info">Web Design</td>
                            </tr>

                            <tr>
                                <th class="table-primary">Friday</th>
                                <td class="table-primary">Fundamentals of Web Application Development</td>
                                <td class="table-success">HTML & CSS</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-info">DBMS</td>
                                <td class="table-danger">JavaScript</td>
                                <td class="table-success fw-bold">🍽️ Lunch</td>
                                <td class="table-primary">Mini Project</td>
                                <td class="table-warning fw-bold">☕ Break</td>
                                <td class="table-danger">Python</td>
                            </tr>

                        </tbody>
                    </table>

                </div>
            </div>
        </div>
    </div>

    <!-- Break Timings -->
    <div class="container mb-2">
        <div class="row g-2 text-center">

            <div class="col-4">
                <div class="bg-warning-subtle rounded-3 p-2">
                    <small class="fw-bold">☕ Morning Break</small>
                    <p class="mb-0 small">11:00 - 11:15 AM</p>
                    <span class="badge bg-warning text-dark">15 Min</span>
                </div>
            </div>

            <div class="col-4">
                <div class="bg-success-subtle rounded-3 p-2">
                    <small class="fw-bold">🍽️ Lunch Break</small>
                    <p class="mb-0 small">1:00 - 2:30 PM</p>
                    <span class="badge bg-success">90 Min</span>
                </div>
            </div>

            <div class="col-4">
                <div class="bg-info-subtle rounded-3 p-2">
                    <small class="fw-bold">☕ Afternoon Break</small>
                    <p class="mb-0 small">3:30 - 3:45 PM</p>
                    <span class="badge bg-info text-dark">15 Min</span>
                </div>
            </div>

        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-2">
        <p class="mb-0 fw-bold">📚 CAMU Schedule | Designed by Nithin</p>
        <small class="text-secondary">© 2026 All Rights Reserved</small>
    </footer>

</body>
</html>
```

## OUTPUT:

![alt text](screenshot/CAMU_Timetable.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
