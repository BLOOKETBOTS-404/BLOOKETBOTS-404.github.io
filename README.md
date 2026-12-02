<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Minecraft: Xbox 360 Edition</title>
<style>
  html,body{margin:0;padding:0;width:100%;height:100%;background:#000;overflow:hidden}
  #stage{position:fixed;left:0;top:0;width:100%;height:100%;display:flex;align-items:center;justify-content:center;background:#000}
  #frame{position:relative;background:#000}
  #game,#ui{position:absolute;left:0;top:0;width:100%;height:100%;display:block}
  #game{image-rendering:pixelated;transition:filter .35s ease}
  #game.blur{filter:blur(7px) brightness(.82) saturate(1.05)}
  #ui{image-rendering:pixelated;cursor:none}
  #boot{position:absolute;left:0;top:0;width:100%;height:100%;display:flex;align-items:center;justify-content:center;color:#ddd;font-family:monospace;font-size:14px;text-align:center}
</style>
</head>
<body>
<div id="stage">
  <div id="frame">
    <canvas id="game" width="1280" height="720"></canvas>
    <canvas id="ui" width="1280" height="720"></canvas>
    <div id="boot">Loading...</div>
  </div>
</div>
<script src="js/font.js"></script>
<script src="js/noise.js"></script>
<script src="js/textures.js"></script>
<script src="js/audio.js"></script>
<script src="js/blocks.js"></script>
<script src="js/items.js"></script>
<script src="js/worldgen.js"></script>
<script src="js/world.js"></script>
<script src="js/gl.js"></script>
<script src="js/mesher.js"></script>
<script src="js/render.js"></script>
<script src="js/entities.js"></script>
<script src="js/player.js"></script>
<script src="js/ui.js"></script>
<script src="js/hud.js"></script>
<script src="js/menus.js"></script>
<script src="js/battle.js"></script>
<script src="js/main.js"></script>
</body>
</html>
