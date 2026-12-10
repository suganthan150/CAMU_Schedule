# Ex08 CAMU Schedule using Bootstrap
## Date:10/12/26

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
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

  <!-- Navigation Bar -->
  <nav class="navbar navbar-dark bg-primary">
    <div class="container">
      <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="container my-4">
    <h1 class="text-center mb-4">Class Timetable</h1>

    <div class="table-responsive">
      <table class="table table-bordered table-striped table-hover text-center align-middle">
        <thead class="table-dark">
          <tr>
            <th scope="col">Time</th>
            <th scope="col">Monday</th>
            <th scope="col">Tuesday</th>
            <th scope="col">Wednesday</th>
            <th scope="col">Thursday</th>
            <th scope="col">Friday</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">9:00 - 10:00</th>
            <td>Mathematics</td>
            <td>Physics</td>
            <td>Programming</td>
            <td>English</td>
            <td>Mathematics</td>
          </tr>
          <tr>
            <th scope="row">10:00 - 11:00</th>
            <td>Programming</td>
            <td>Mathematics</td>
            <td>Physics</td>
            <td>Programming</td>
            <td>Database Systems</td>
          </tr>
          <tr>
            <th scope="row">11:00 - 12:00</th>
            <td>English</td>
            <td>Database Systems</td>
            <td>Mathematics</td>
            <td>Physics</td>
            <td>English</td>
          </tr>
          <tr class="table-warning">
            <th scope="row">12:00 - 1:00</th>
            <td colspan="5">Lunch Break</td>
          </tr>
          <tr>
            <th scope="row">1:00 - 2:00</th>
            <td>Physics Lab</td>
            <td>Programming Lab</td>
            <td>Database Lab</td>
            <td>Mathematics</td>
            <td>Programming</td>
          </tr>
          <tr>
            <th scope="row">2:00 - 3:00</th>
            <td>Physics Lab</td>
            <td>Programming Lab</td>
            <td>Database Lab</td>
            <td>Library</td>
            <td>Sports</td>
          </tr>
        </tbody>
      </table>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-dark text-white text-center py-3 mt-4">
    <div class="container">
      <p class="mb-0">Created by <strong>shrishanth</strong></p>
    </div>
  </footer>

</body>

```


## OUTPUT:
<img width="1045" height="468" alt="Screenshot 2026-12-10 133423" src="https://github.com/user-attachments/assets/0b93e63c-05fa-4baa-86e1-55d80b72314a" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
