# Ex.06 Design of a Standard Calculator
## Date:07.12.2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
``` 
bey.html
<html>
<head>
    <title>calculator</title>
    <link rel="stylesheet" href="bey.css">
</head>

<body>
    <h1>
        Santhosh kumar k (26019408)
    </h1>


<div class="calculator">

    <h1>sandy</h1>

    <div id="display">
        
    </div>
    
    <br>

    <button onclick="beybladeNumber('7')">7</button>
    <button onclick="beybladeNumber('8')">8</button>
    <button onclick="beybladeNumber('9')">9</button>
    <button onclick="beybladeOperator('/')">/</button>

    <br>

    <button onclick="beybladeNumber('4')">4</button>
    <button onclick="beybladeNumber('5')">5</button>
    <button onclick="beybladeNumber('6')">6</button>
    <button onclick="beybladeOperator('*')">*</button>

    <br>

    <button onclick="beybladeNumber('1')">1</button>
    <button onclick="beybladeNumber('2')">2</button>
    <button onclick="beybladeNumber('3')">3</button>
    <button onclick="beybladeOperator('-')">-</button>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="beybladeNumber('0')">0</button>
    <button onclick="vijay()">=</button>
    <button onclick="beybladeOperator('+')">+</button>

    <br>

    

</div>

<script src="bey.js"></script>

</body>
</html>
bey.css
body {
    background-color: orangered;
    text-align: center;
    font-family: Arial;
}

.calculator {
    background-color: orange;
    width: 280px;
    padding: 20px;
    border-radius: 12px;
    margin: 50px auto;
}

#display {
    background-color:aqua;
    color: blueviolet(47, 28, 81);
    padding: 15px;
    margin-bottom: 15px;
    text-align: right;
    border-radius: 5px;
}

button {
    width: 55px;
    height: 45px;
    margin: 5px;
    border: none;
    border-radius: 6px;
    background-color: whitesmoke;
    font-size: 18px;
}

button:hover {
    background-color: palevioletred;
}
bey.js
let display = document.getElementById("display");

function beybladeNumber(number) {
    if (display.innerHTML === "0" ||
        display.innerHTML === "Error") {
        display.innerHTML = number;
    }
    else {
        display.innerHTML += number;
    }
}

function beybladeOperator(operator) {
    display.innerHTML += operator;
}

function clearDisplay() {
    display.innerHTML = "0";
}

function vijay() {
    try {
        display.innerHTML = eval(display.innerHTML);
    }
    catch {
        display.innerHTML = "Error";
    }
}

```

# OUTPUT:

![alt text](<Screenshot (86).png>)


![alt text](<Screenshot (87).png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
