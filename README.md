1 New Folder index.Html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <!-- Calculator -->
     <div class="calculator">
        <input type="text" id="display" disabled>
        <div class="buttons">
            <button>7</button>
            <button>8</button>
            <button>9</button>
            <button>/</button>

            <button>4</button>
            <button>5</button>
            <button>6</button>
            <button>*</button>

            <button>1</button>
            <button>2</button>
            <button>3</button>
            <button>-</button>

            <button>0</button>
            <button>.</button>
            <button id="equals">=</button>
            <button>+</button>

            <button id="clear">C</button>
        </div>
     </div>
     <script src="./script.js"></script>
</body>
</html>

2 Folder script.js

// 

// 

const display = document.getElementById("display");
const buttons = document.querySelectorAll("button");
const equals = document.getElementById("equals")
const clear = document.getElementById("clear")


let currentInput = "";


// Handle numbers & operators click
// event handler

buttons.forEach(button=> {
    button.addEventListener("click", ()=>{
        const value = button.innerText;
        if(value === "=" || value === "C") return;
        // currentInput = currentInput + value
        // currentInput = 0 + 1 = 1
        // cuurentInput = 1 + 10 = 11
        // ............
        currentInput += value;
        display.value = currentInput;
    })
})

// handle equaL
equals.addEventListener("click", ()=>{
    try{
        currentInput = eval(currentInput.toString())
        display.value = currentInput;
    }catch(error){
        display.value = "Error"
        currentInput = ""
    }
})

// Handle clear(c)
clear.addEventListener("click", ()=>{
    currentInput = "";
    display.value = ""
})

3 Folder style.css

/* Google Font */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600&display=swap');

/* Reset */
*{
    margin:2;
    padding:2;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

/* Body */
body{
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    background:linear-gradient(135deg,#0f172a,#1e293b,#334155);
}

/* Calculator */
.calculator{
    width:360px;
    padding:25px;
    border-radius:25px;
    background:rgba(255,255,255,.08);
    backdrop-filter:blur(18px);
    -webkit-backdrop-filter:blur(18px);
    border:1px solid rgba(255,255,255,.15);
    box-shadow:
    0 20px 40px rgba(0,0,0,.4),
    inset 0 1px 1px rgba(255,255,255,.15);
}

/* Display */
#display{
    width:100%;
    height:85px;
    border:none;
    outline:none;
    border-radius:18px;
    margin-bottom:20px;
    padding:0 18px;
    text-align:right;
    font-size:2rem;
    font-weight:600;
    color:#fff;
    background:rgba(255,255,255,.08);
    box-shadow:inset 0 0 15px rgba(0,0,0,.4);
}

/* Grid */
.buttons{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:15px;
}

/* Buttons */
button{
    height:68px;
    border:none;
    border-radius:18px;
    font-size:1.4rem;
    font-weight:600;
    cursor:pointer;
    color:#fff;
    background:rgba(255,255,255,.08);
    backdrop-filter:blur(5px);
    transition:.25s;
    box-shadow:
    0 6px 15px rgba(0,0,0,.3),
    inset 0 1px 1px rgba(255,255,255,.08);
}

/* Hover */
button:hover{
    transform:translateY(-4px);
    background:rgba(255,255,255,.18);
}

/* Click */
button:active{
    transform:scale(.95);
}

/* Operators */
button:nth-child(4),
button:nth-child(8),
button:nth-child(12),
button:nth-child(16){
    background:#f59e0b;
}

button:nth-child(4):hover,
button:nth-child(8):hover,
button:nth-child(12):hover,
button:nth-child(16):hover{
    background:#d97706;
}

/* Equal */
#equals{
    background:#22c55e;
}

#equals:hover{
    background:#16a34a;
}

/* Clear */
#clear{
    grid-column:span 4;
    background:#ef4444;
    height:60px;
}

#clear:hover{
    background:#dc2626;
}
