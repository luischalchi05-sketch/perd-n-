<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Perdóname 💔➡️❤️</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #ff9a9e, #fad0c4);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            max-width: 400px;
        }

        h1 {
            color: #e63946;
        }

        p {
            font-size: 18px;
            margin-bottom: 25px;
        }

        button {
            font-size: 16px;
            padding: 10px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        #yes {
            background-color: #38b000;
            color: white;
        }

        #no {
            background-color: #adb5bd;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

<div class="card">
    <h1>Perdón, amor 🥺</h1>
    <p>
        Sé que la regué y no hay excusa.  
        Solo quiero que sepas que te amo y que me importas más que mi orgullo.
    </p>

    <button id="yes" onclick="perdonado()">Sí, te perdono ❤️</button>
    <button id="no">No</button>
</div>

<script>
    const noButton = document.getElementById("no");

    noButton.addEventListener("mouseover", () => {
        const x = Math.random() * (window.innerWidth - 100);
        const y = Math.random() * (window.innerHeight - 50);
        noButton.style.left = x + "px";
        noButton.style.top = y + "px";
    });

    function perdonado() {
        document.body.innerHTML = `
            <div style="
                display:flex;
                justify-content:center;
                align-items:center;
                height:100vh;
                font-family:Arial;
                background:linear-gradient(135deg,#a1ffce,#faffd1);
                text-align:center;">
                <h1>Gracias por perdonarme ❤️<br>
                Prometo hacerlo mejor 🫶</h1>
            </div>
        `;
    }
</script>

</body>
</html>
