# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
smily.html

<html>
    <head>
        <title>
            Smiley
        </title>
        <style>
            body
            {
                text-align: center;
                background-color: antiquewhite;
            }
            canvas
            {
                border-style: solid;
                border-width: 3px;
                border-color: black;
            }
        </style>
    </head>
    <body align="center">
        <canvas id="sm" width="600" height="600">
            <script>
                var c= document.getElementById("sm");
                var ct= c.getContext('2d');
                ct.beginPath();
                ct.arc(300,300,150,0,2*Math.PI);
                ct.fillStyle="yellow";
                ct.fill();
                ct.beginPath();
                ct.arc(230,250,20,0,2*Math.PI);
                ct.fillStyle="black";
                ct.fill();
                ct.beginPath();
                ct.arc(370,250,20,0,2*Math.PI);
                ct.fillStyle="black";
                ct.fill();
                ct.beginPath();
                ct.arc(300,350,50,0,Math.PI);
                ct.fillStyle="red";
                ct.fill();
                ct.font="6px";
                ct.fillStyle="black";
                ct.fillText("Sanjana Sakthi G",270,500);
                ct.fillText("26002950",280,530)
            </script>
        </canvas>
    </body>
</html>

```

## OUTPUT

![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
