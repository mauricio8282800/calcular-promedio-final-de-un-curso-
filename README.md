<!DOCTYPE html>
<html>
<head>
    <title>Calculadora de Nota Final</title>
</head>
<body>

    <h2>Calculadora de Nota Final</h2>

    <label>Parcial:</label>
    <input type="number" id="parcial"><br><br>

    <label>Prácticas:</label>
    <input type="number" id="practicas"><br><br>

    <label>Actitudinal:</label>
    <input type="number" id="actitudinal"><br><br>

    <button onclick="calcular()">Calcular</button>

    <h3 id="resultado"></h3>

    <script>
        function calcular() {
            let parcial = parseFloat(document.getElementById("parcial").value);
            let practicas = parseFloat(document.getElementById("practicas").value);
            let actitudinal = parseFloat(document.getElementById("actitudinal").value);

            let nota_final = (parcial * 0.5) + (practicas * 0.4) + (actitudinal * 0.1);

            document.getElementById("resultado").innerHTML =
                "Tu nota final es: " + nota_final.toFixed(2);
        }
    </script>

</body>
</html>
