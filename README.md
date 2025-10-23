# gola-
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Calabaza de Halloween</title>
<style>
  body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: #1a1a1a;
  }
  canvas {
    background-color: #1a1a1a;
  }
</style>
</head>
<body>
<canvas id="calabaza" width="400" height="400"></canvas>
<script>
const canvas = document.getElementById('calabaza');
const ctx = canvas.getContext('2d');

// Cuerpo de la calabaza
ctx.fillStyle = 'orange';
ctx.beginPath();
ctx.ellipse(200, 220, 100, 120, 0, 0, Math.PI * 2);
ctx.fill();
ctx.closePath();

// Ojos
ctx.fillStyle = 'black';
ctx.beginPath();
ctx.moveTo(160, 180);
ctx.lineTo(180, 160);
ctx.lineTo(200, 180);
ctx.closePath();
ctx.fill();

ctx.beginPath();
ctx.moveTo(240, 180);
ctx.lineTo(260, 160);
ctx.lineTo(280, 180);
ctx.closePath();
ctx.fill();

// Boca
ctx.beginPath();
ctx.moveTo(160, 260);
ctx.quadraticCurveTo(200, 300, 240, 260);
ctx.quadraticCurveTo(200, 320, 160, 260);
ctx.fill();

</script>
</body>
</html>
