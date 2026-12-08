# Ex08 CAMU Schedule using Bootstrap
## Date:8/12/2026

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
<html>
    <head>
        <title>slot time table 2026</title>
        <link rel="stylesheet" 
 href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>

	<b><caption>Slot time table 2026 - KANISHKA B(26010203)</caption></b>
    <table class="table">
		<tr class="bg-success">
			<th>DAY/TIME</th>
			<th>MONDAY</th>
			<th>TUESDAY</th>
			<th>WEDNESDAY</th>
            <th>THURSDAY</th>
            <th>FRIDAY</th>
            <th>SATURADY</th>
		</tr>
        <tr class="bg-success">
			<td class="bg-danger">08-9:30</td>
			<td> EDM</td>
			<td>-</td>
			<td>EDM</td>
            <td>PY</td>
            <td>STAT</td>
            <td>-</td>
            <td class="bg-info"></td>
		</tr>
        <tr class="bg-success">
			<td class="bg-dnager">09:45-11:15</td>
			<td>EDM</td>
			<td>FWAD</td>
			<td class="bg-info">-</td>
            <td>STAT</td>
            <td>FWAD</td>
            <td>CM</td>
		</tr>
        <tr class="bg-success">
        <td class="bg-warning">11:30-12:15</td>
        <td colspan="6"><center>LUNCH</center></td>
		</tr>
        <tr  class="bg-success">
        <td class="bg-dnager">12:15-1:00</td>
        <td colspan="6"><center>Mentor meet</center></td>
		</tr>
         <tr class="bg-sucess">
			 <td class="bg-danger">1:15-2:45</td>
			<td>FWAD</td>
			<td>BEEE</td>
			<td class="bg-info">-</td>
            <td>CE</td>
            <td class="bg-warning">-</td>
            <td class="bg-warning">-</td>
		</tr>
         <tr class="bg-success">
			<td class="bg-danger">3:00-4:30</td>
			<td > CA</td>
			<td>PY</td>
			<td>CE</td>
            <td>-</td>
            <td class="bg-info">-</td>
            <td class="bg-info">-</td>
		</tr>


        <center><table border="1" cellspacing="2" cellpadding="10"></center>
<tr class="bg-warning">
			<th>S.NO</th>
			<th>SUBJECT CODE</th>
			<th>SUBJECT NAME</th>
		</tr>
        <tr>
			<td  class="bg-info">1</td>
			<td>19AI414</td>
			<td>Fundamentals of Web Application Development(FWAD)</td>
		</tr>
         <tr>
			<td  class="bg-info">2</td>
			<td>19AI301 </td>
			<td>Python programming (PY)</td>
		</tr>
        <tr>
			<td  class="bg-info">3</td>
			<td>19MA211</td>
			<td> Statistics and Numerical(STAT)</td>
		</tr>
         <tr>
			<td class="bg-info">4</td>
			<td>19EN101 </td>
			<td>Communicative English(CE)</td>
		</tr>
         <tr>
			<td class="bg-info">5</td>
			<td>19AI302 </td>
			<td>Engineering Design and Modelling(EDM)</td>
		</tr>
         <tr>
			<td  class="bg-info">6</td>
			<td>19CS305 </td>
			<td>Computer Architecture(CA)</td>
		</tr>
         <tr>
			<td  class="bg-info">7</td>
			<td>19EEE305 </td>
			<td> Basic Electrical, Electronics and Measurement Engineering(BEEE)</td>
		</tr>
	</tabel>

	</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-08 215832.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
