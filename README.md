EX-07 JavaScript Drawing Application
07/12/2026

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
```
<html>
<head>
    <title>Smiley</title>
    <link rel="stylesheet" href="emoji.css">
</head>

<body>
    <header>
        <h2>Smiley</h2>
    </header>

    <div class="canva">
    <canvas id="emoji" width="400" height="400"></canvas>
    </div>

    <script>
        var c = document.getElementById('emoji');
        var ctx = c.getContext('2d');

        ctx.beginPath();
        ctx.arc(200, 200, 155, 0, 2 * Math.PI);
        ctx.fillStyle = 'yellow';
        ctx.fill();
        ctx.beginPath();
        ctx.arc(140, 140, 20, 0, 2 * Math.PI);
        ctx.fillStyle = 'black';
        ctx.fill();
        ctx.beginPath();
        ctx.arc(260, 140, 20, 0, 2 * Math.PI);
        ctx.fillStyle = 'black';
        ctx.fill();
        ctx.beginPath();
        ctx.arc(200, 210, 92, 0, Math.PI);
        ctx.fillStyle = 'red';
        ctx.fill();

    </script>

    <footer>
        <h3>&copy; SEPHANO SPANKLAER S (26011253)</h3>
    </footer>

</body>
</html>
```
<br>
emoji.css

```
body {
    margin: 0;
    font-family: Arial;
    background-color: oldlace;
}

header {
    background-color: rgb(60, 79, 45);
    color: oldlace;
    text-align: center;
    padding: 5px;
}

canvas {
    width: 400px;
    height: 400px;
    border: 2px solid black;
    border-radius: 20px;
    margin-top: 30px;
    margin-bottom: 30px;
}

.canva {
    text-align: center;
}

footer {
    background-color: rgb(60, 79, 45);
    color: oldlace;
    text-align: center;
    padding: 6.5px;
    margin-top: 83px;
}
```
OUTPUT
<img width="1005" height="510" alt="image" src="https://github.com/user-attachments/assets/273e6c84-0f55-41fa-9802-e7a003087cf1" />

RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
