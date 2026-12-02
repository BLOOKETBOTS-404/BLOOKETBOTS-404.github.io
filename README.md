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
<script>
// ============================================================
// font.js — original 5x7 pixel bitmap font + text renderer
// Drop-shadow text like classic console UIs.
// ============================================================
'use strict';

// Each glyph: [width, 7 row values (5-bit rows, MSB left)]
var FONT = {
  'A':[5,'0E,11,11,1F,11,11,11'], 'B':[5,'1E,11,11,1E,11,11,1E'], 'C':[5,'0E,11,10,10,10,11,0E'],
  'D':[5,'1E,11,11,11,11,11,1E'], 'E':[4,'1F,10,10,1E,10,10,1F'], 'F':[4,'1F,10,10,1E,10,10,10'],
  'G':[5,'0E,11,10,17,11,11,0F'], 'H':[5,'11,11,11,1F,11,11,11'], 'I':[3,'0E,04,04,04,04,04,0E'],
  'J':[4,'07,02,02,02,02,12,0C'], 'K':[5,'11,12,14,18,14,12,11'], 'L':[4,'10,10,10,10,10,10,1F'],
  'M':[5,'11,1B,15,15,11,11,11'], 'N':[5,'11,19,15,13,11,11,11'], 'O':[5,'0E,11,11,11,11,11,0E'],
  'P':[5,'1E,11,11,1E,10,10,10'], 'Q':[5,'0E,11,11,11,15,12,0D'], 'R':[5,'1E,11,11,1E,14,12,11'],
  'S':[5,'0F,10,10,0E,01,01,1E'], 'T':[5,'1F,04,04,04,04,04,04'], 'U':[5,'11,11,11,11,11,11,0E'],
  'V':[5,'11,11,11,11,11,0A,04'], 'W':[5,'11,11,11,15,15,15,0A'], 'X':[5,'11,11,0A,04,0A,11,11'],
  'Y':[5,'11,11,0A,04,04,04,04'], 'Z':[5,'1F,01,02,04,08,10,1F'],
  'a':[4,'00,00,0E,01,0F,11,0F'], 'b':[4,'10,10,1E,11,11,11,1E'], 'c':[4,'00,00,0F,10,10,10,0F'],
  'd':[4,'01,01,0F,11,11,11,0F'], 'e':[4,'00,00,0E,11,1F,10,0F'], 'f':[4,'06,08,1E,08,08,08,08'],
  'g':[4,'00,0F,11,11,0F,01,1E'], 'h':[4,'10,10,1E,11,11,11,11'], 'i':[2,'03,00,03,03,03,03,03'],
  'j':[3,'02,00,02,02,02,12,0C'], 'k':[4,'10,10,12,14,18,14,12'], 'l':[3,'0C,04,04,04,04,04,0C'],
  'm':[5,'00,00,1A,15,15,15,15'], 'n':[4,'00,00,1E,11,11,11,11'], 'o':[4,'00,00,0E,11,11,11,0E'],
  'p':[4,'00,1E,11,11,1E,10,10'], 'q':[4,'00,0F,11,11,0F,01,01'], 'r':[4,'00,00,1C,12,10,10,10'],
  's':[4,'00,00,0F,10,0E,01,1E'], 't':[3,'08,08,1E,08,08,08,06'], 'u':[4,'00,00,11,11,11,11,0F'],
  'v':[4,'00,00,11,11,11,0A,04'], 'w':[5,'00,00,11,11,15,15,0A'], 'x':[4,'00,00,11,0A,04,0A,11'],
  'y':[4,'00,11,11,11,0F,01,1E'], 'z':[4,'00,00,1F,02,04,08,1F'],
  '0':[5,'0E,11,13,15,19,11,0E'], '1':[3,'04,0C,04,04,04,04,0E'], '2':[4,'0E,11,01,02,04,08,1F'],
  '3':[4,'0E,11,01,06,01,11,0E'], '4':[5,'02,06,0A,12,1F,02,02'], '5':[4,'1F,10,1E,01,01,11,0E'],
  '6':[4,'06,08,10,1E,11,11,0E'], '7':[4,'1F,01,02,04,08,08,08'], '8':[4,'0E,11,11,0E,11,11,0E'],
  '9':[4,'0E,11,11,0F,01,02,0C'],
  ' ':[3,'00,00,00,00,00,00,00'], '.':[2,'00,00,00,00,00,0C,0C'], ',':[2,'00,00,00,00,0C,04,08'],
  ':':[2,'00,0C,0C,00,0C,0C,00'], ';':[2,'00,0C,0C,00,0C,04,08'], '!':[2,'03,03,03,03,03,00,03'],
  '?':[4,'0E,11,01,06,04,00,04'], "'":[1,'04,04,08,00,00,00,00'], '"':[3,'0A,0A,00,00,00,00,00'],
  '-':[4,'00,00,00,0E,00,00,00'], '+':[5,'00,04,04,1F,04,04,00'], '=':[5,'00,00,1F,00,1F,00,00'],
  '/':[4,'01,01,02,04,08,10,10'], '\\':[4,'10,10,08,04,02,01,01'], '(':[3,'02,04,08,08,08,04,02'],
  ')':[3,'08,04,02,02,02,04,08'], '[':[3,'0E,08,08,08,08,08,0E'], ']':[3,'0E,02,02,02,02,02,0E'],
  '<':[4,'02,04,08,10,08,04,02'], '>':[4,'08,04,02,01,02,04,08'], '*':[5,'00,11,0A,04,0A,11,00'],
  '#':[5,'0A,0A,1F,0A,1F,0A,0A'], '%':[5,'19,1A,02,04,08,0B,13'], '&':[5,'0C,12,14,08,15,12,0D'],
  '_':[5,'00,00,00,00,00,00,1F'], '|':[1,'04,04,04,04,04,04,04'], '~':[4,'00,00,0A,15,00,00,00'],
  '\u2192':[5,'00,04,02,1F,02,04,00'], '\u2190':[5,'00,04,08,1F,08,04,00'],
  '\u2191':[5,'04,0E,15,04,04,04,04'], '\u2193':[5,'04,04,04,04,15,0E,04'],
  '\u25B6':[3,'00,40,60,70,60,40,00'], '\u25C0':[3,'00,04,06,07,06,04,00'],
  '\u00D7':[5,'00,11,0A,04,0A,11,00'], '\u2665':[5,'00,0A,1F,1F,0E,04,00'],
  '\u2022':[3,'00,00,04,0E,0E,04,00'],
  '\u00A9':[5,'0E,11,16,14,16,11,0E'],   // (c) circle with small c
  '\u2014':[4,'00,00,00,0F,00,00,00']    // em dash
};

(function () {
  var keys = Object.keys(FONT);
  var order = [];
  var atlasW = 0;
  for (var i = 0; i < keys.length; i++) {
    var k = keys[i];
    var d = FONT[k];
    var rows = d[1].split(',');
    var parsed = [];
    // --- normalize: find the ink extent, shift it to column 0 so no
    // glyph ever paints into the 1px gap (letters used to merge together)
    var minX = 5, maxX = -1;
    for (var r = 0; r < 7; r++) {
      var v = parseInt(rows[r], 16);
      for (var x = 0; x < 5; x++) {
        if (v & (1 << (4 - x))) { if (x < minX) minX = x; if (x > maxX) maxX = x; }
      }
      parsed.push(v);
    }
    var w;
    if (maxX < 0) { minX = 0; w = d[0]; }        // blank glyph (space): keep cell
    else {
      for (var r2 = 0; r2 < 7; r2++) parsed[r2] <<= minX; // left-align ink (bit index grows)
      w = maxX - minX + 1;
    }
    FONT[k] = { w: w, rows: parsed, x: atlasW };
    atlasW += w + 1;
    order.push(k);
  }

  // White master atlas (glyphs side by side, 7px tall, 1px gap)
  var master = document.createElement('canvas');
  master.width = atlasW; master.height = 7;
  var mctx = master.getContext('2d');
  mctx.fillStyle = '#fff';
  for (var i2 = 0; i2 < order.length; i2++) {
    var g = FONT[order[i2]];
    for (var y = 0; y < 7; y++) {
      var bits = g.rows[y];
      for (var x = 0; x < 5; x++) {
        if (bits & (1 << (4 - x))) mctx.fillRect(g.x + x, y, 1, 1);
      }
    }
  }

  function shadeColor(hex, f) {
    // hex '#rrggbb' multiply rgb by f
    var n = parseInt(hex.slice(1), 16);
    var r = Math.min(255, Math.round(((n >> 16) & 255) * f));
    var g = Math.min(255, Math.round(((n >> 8) & 255) * f));
    var b = Math.min(255, Math.round((n & 255) * f));
    return 'rgb(' + r + ',' + g + ',' + b + ')';
  }

  var tintCache = {}; // color -> {img}
  function tinted(color) {
    if (tintCache[color]) return tintCache[color];
    var c = document.createElement('canvas');
    c.width = master.width; c.height = master.height;
    var cx = c.getContext('2d');
    cx.drawImage(master, 0, 0);
    cx.globalCompositeOperation = 'source-in';
    cx.fillStyle = color;
    cx.fillRect(0, 0, c.width, c.height);
    tintCache[color] = c;
    return c;
  }

  window.textW = function (str, s) {
    s = s || 2;
    var w = 0;
    str = String(str);
    for (var i = 0; i < str.length; i++) {
      var g = FONT[str[i]] || FONT['?'];
      w += (g.w + 1) * s;
    }
    return w - s;
  };

  // drawText(ctx, text, x, y, opts)
  // opts: s (scale), col, shadow(bool), shadowCol, align ('left'|'center'|'right'), alpha
  window.drawText = function (ctx, text, x, y, opts) {
    opts = opts || {};
    var s = opts.s || 2;
    var col = opts.col || '#ffffff';
    var shadow = opts.shadow !== false;
    text = String(text);
    var w = window.textW(text, s);
    if (opts.align === 'center') x -= Math.floor(w / 2);
    else if (opts.align === 'right') x -= w;
    var prevA = ctx.globalAlpha;
    if (opts.alpha !== undefined) ctx.globalAlpha = prevA * opts.alpha;
    ctx.imageSmoothingEnabled = false;
    var cx = x;
    if (shadow) {
      var scol = opts.shadowCol || shadeColor(col, 0.25);
      var sc = tinted(scol);
      var sx = cx + s;
      for (var i = 0; i < text.length; i++) {
        var g = FONT[text[i]] || FONT['?'];
        if (text[i] !== ' ') ctx.drawImage(sc, g.x, 0, g.w, 7, sx, y + s, g.w * s, 7 * s);
        sx += (g.w + 1) * s;
      }
    }
    var tc = tinted(col);
    for (var j = 0; j < text.length; j++) {
      var g2 = FONT[text[j]] || FONT['?'];
      if (text[j] !== ' ') ctx.drawImage(tc, g2.x, 0, g2.w, 7, cx, y, g2.w * s, 7 * s);
      cx += (g2.w + 1) * s;
    }
    ctx.globalAlpha = prevA;
    return w;
  };

  // Big blocky title text with 3D extrusion (used for the logo)
  window.drawTitleText = function (ctx, text, x, y, s, mainCol, depthCol, depth) {
    depth = depth || Math.max(1, Math.floor(s / 2));
    for (var d = depth; d >= 1; d--) {
      window.drawText(ctx, text, x + d, y + d, { s: s, col: depthCol, shadow: false });
    }
    window.drawText(ctx, text, x, y, { s: s, col: mainCol, shadow: false });
    window.drawText(ctx, text, x, y, { s: s, col: shadeColor(mainCol, 1.6) === mainCol ? '#ffffff' : '#ffffff', shadow: false, alpha: 0.18 });
  };
})();

</script>
<script>
// ============================================================
// noise.js — seeded RNG + value noise (2D/3D) + fbm
// ============================================================
'use strict';

window.strSeed = function (str) {
  var h = 1779033703 ^ str.length;
  for (var i = 0; i < str.length; i++) {
    h = Math.imul(h ^ str.charCodeAt(i), 3432918353);
    h = (h << 13) | (h >>> 19);
  }
  return (h >>> 0) || 1;
};

window.mulberry32 = function (a) {
  a = a >>> 0;
  return function () {
    a |= 0; a = (a + 0x6D2B79F5) | 0;
    var t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
};

function ihash(x, y, z, seed) {
  var h = Math.imul(x, 374761393) ^ Math.imul(y, 668265263) ^ Math.imul(z, 2147483647) ^ Math.imul(seed, 1274126177);
  h = Math.imul(h ^ (h >>> 13), 1103515245);
  h ^= h >>> 16;
  return (h >>> 0) / 4294967296;
}

function fade(t) { return t * t * t * (t * (t * 6 - 15) + 10); }
function lerp(a, b, t) { return a + (b - a) * t; }

window.Noise = function (seed) {
  this.seed = seed >>> 0;
};

// value noise 0..1
Noise.prototype.n2 = function (x, y) {
  var xi = Math.floor(x), yi = Math.floor(y);
  var xf = x - xi, yf = y - yi;
  var u = fade(xf), v = fade(yf);
  var a = ihash(xi, yi, 0, this.seed), b = ihash(xi + 1, yi, 0, this.seed);
  var c = ihash(xi, yi + 1, 0, this.seed), d = ihash(xi + 1, yi + 1, 0, this.seed);
  return lerp(lerp(a, b, u), lerp(c, d, u), v);
};

Noise.prototype.n3 = function (x, y, z) {
  var xi = Math.floor(x), yi = Math.floor(y), zi = Math.floor(z);
  var xf = x - xi, yf = y - yi, zf = z - zi;
  var u = fade(xf), v = fade(yf), w = fade(zf);
  var c000 = ihash(xi, yi, zi, this.seed), c100 = ihash(xi + 1, yi, zi, this.seed);
  var c010 = ihash(xi, yi + 1, zi, this.seed), c110 = ihash(xi + 1, yi + 1, zi, this.seed);
  var c001 = ihash(xi, yi, zi + 1, this.seed), c101 = ihash(xi + 1, yi, zi + 1, this.seed);
  var c011 = ihash(xi, yi + 1, zi + 1, this.seed), c111 = ihash(xi + 1, yi + 1, zi + 1, this.seed);
  return lerp(
    lerp(lerp(c000, c100, u), lerp(c010, c110, u), v),
    lerp(lerp(c001, c101, u), lerp(c011, c111, u), v),
    w);
};

// fbm 0..1
Noise.prototype.fbm2 = function (x, y, oct, persist) {
  oct = oct || 4; persist = persist === undefined ? 0.5 : persist;
  var sum = 0, amp = 1, tot = 0;
  for (var i = 0; i < oct; i++) {
    sum += this.n2(x, y) * amp;
    tot += amp;
    amp *= persist;
    x *= 2; y *= 2;
  }
  return sum / tot;
};

Noise.prototype.fbm3 = function (x, y, z, oct, persist) {
  oct = oct || 3; persist = persist === undefined ? 0.5 : persist;
  var sum = 0, amp = 1, tot = 0;
  for (var i = 0; i < oct; i++) {
    sum += this.n3(x, y, z) * amp;
    tot += amp;
    amp *= persist;
    x *= 2; y *= 2; z *= 2;
  }
  return sum / tot;
};

// ridge noise for hills 0..1
Noise.prototype.ridge2 = function (x, y, oct) {
  var n = this.fbm2(x, y, oct || 4);
  return 1 - Math.abs(n * 2 - 1);
};

</script>
<script>
// ============================================================
// textures.js — fully procedural texture atlas (blocks, items,
// particles) + entity atlas (mobs, player skins) + icon cache.
// Every pixel is generated by original code — no external assets.
// ============================================================
'use strict';

var Tex = {
  size: 512,          // atlas pixels
  tileN: 32,          // tiles per row
  tile: 16,           // tile px
  canvas: null,       // block/item atlas canvas
  glTex: null,
  entCanvas: null,    // entity atlas
  entGlTex: null,
  idx: {},            // name -> tile index
  icons: {},          // item id -> icon canvas (48x48)
  pack: 'vanilla'
};

// ---------- pixel painter helper ----------
function Painter(ctx, seedStr) {
  this.c = ctx;
  this.rnd = mulberry32(strSeed(seedStr));
}
Painter.prototype = {
  set: function (x, y, col) {
    if (x < 0 || y < 0 || x > 15 || y > 15) return;
    this.c.fillStyle = col;
    this.c.fillRect(x, y, 1, 1);
  },
  fill: function (col) { this.c.fillStyle = col; this.c.fillRect(0, 0, 16, 16); },
  clear: function () { this.c.clearRect(0, 0, 16, 16); },
  noise: function (cols) {
    for (var y = 0; y < 16; y++) for (var x = 0; x < 16; x++) {
      this.c.fillStyle = cols[(this.rnd() * cols.length) | 0];
      this.c.fillRect(x, y, 1, 1);
    }
  },
  rect: function (x, y, w, h, col) { this.c.fillStyle = col; this.c.fillRect(x, y, w, h); },
  speckle: function (col, n) {
    for (var i = 0; i < n; i++) this.set((this.rnd() * 16) | 0, (this.rnd() * 16) | 0, col);
  },
  pick: function (cols) { return cols[(this.rnd() * cols.length) | 0]; },
  vline: function (x, y0, y1, col) { this.rect(x, y0, 1, y1 - y0 + 1, col); },
  hline: function (y, x0, x1, col) { this.rect(x0, y, x1 - x0 + 1, 1, col); }
};

// ---------- palettes ----------
var PAL = {
  grassPlains: ['#8ab84f', '#7fae45', '#94c257', '#76a43e'],
  grassForest: ['#5f9e3c', '#559336', '#69a944', '#4d8a30'],
  grassJungle: ['#4e9e38', '#469233', '#58ab41', '#3f8a2e'],
  dirt: ['#8a6244', '#7d593d', '#946b4b', '#715138', '#866041'],
  stone: ['#7e7e7e', '#777777', '#868686', '#707070'],
  cobbleDark: ['#4c4c4c', '#565656'],
  cobbleLite: ['#828282', '#8a8a8a', '#767676'],
  sand: ['#dbd3a0', '#d1c895', '#e2daab', '#cfc48d'],
  gravel: ['#847e7c', '#6f6a68', '#948e8a', '#7a7069', '#8d8783'],
  logOak: ['#6b5433', '#5f4a2c', '#75603c', '#54411f'],
  logTop: ['#b8945f', '#a5824f', '#c3a06b'],
  birch: ['#d7d3c8', '#cfcabc', '#e0dcd2'],
  spruce: ['#4a3625', '#402e1f', '#553f2b'],
  jungle: ['#57452a', '#5f4c30', '#4e3c22'],
  planks: ['#9c7f4e', '#94784a', '#a48755', '#8b7043'],
  leafOak: ['#4a7a28', '#427123', '#558830', '#3a671e'],
  leafBirch: ['#6e9a4a', '#648f42', '#79a554', '#5a8339'],
  leafSpruce: ['#2e5535', '#284c2f', '#35603c', '#224429'],
  leafJungle: ['#3f8a2e', '#387f28', '#479637', '#317424'],
  water: ['#3057c4', '#2b4fb8', '#3660d2', '#2949ad'],
  lava: ['#d96514', '#e87e1e', '#c44c0d', '#f2a327'],
  woolWhite: ['#e9e9e9', '#e0e0e0', '#f2f2f2'],
  clay: ['#9aa3b0', '#9099a6', '#a3acb8'],
  obsidian: ['#17101f', '#1d1428', '#0f0a16', '#251b33'],
  quartz: ['#ece9e2', '#e4e0d8', '#f4f1ea'],
  glow: ['#f7d67c', '#eecb6a', '#b8863c'],
  bedrock: ['#3a3a3a', '#575757', '#2a2a2a', '#666666'],
  tnt: ['#d63c19', '#c33212', '#e24a22']
};

// ---------- tile registry ----------
var TILE_PAINTERS = {};

function tileDef(name, fn) { TILE_PAINTERS[name] = fn; }

function dirtPaint(p) { p.noise(PAL.dirt); p.speckle('#5e4630', 8); p.speckle('#9c7350', 5); }

function stonePaint(p) {
  p.noise(PAL.stone);
  for (var i = 0; i < 5; i++) {
    var x = (p.rnd() * 14) | 0, y = (p.rnd() * 14) | 0;
    p.rect(x, y, 2, 1, '#6a6a6a'); p.rect(x + 1, y + 1, 2, 1, '#8d8d8d');
  }
}

function planksPaint(p) {
  p.noise(PAL.planks);
  for (var b = 0; b < 4; b++) {
    p.hline(b * 4 + 3, 0, 15, '#6b5433');
    var jx = (p.rnd() * 12 + 2) | 0;
    p.vline(jx, b * 4, b * 4 + 3, '#7d6340');
    p.set(jx + 2, b * 4 + 1, '#b1935e');
  }
}

function cobblePaint(p) {
  p.fill('#3f3f3f');
  var stones = [[0, 0, 5, 5], [6, 0, 4, 4], [11, 0, 5, 5], [0, 6, 4, 4], [5, 5, 6, 5], [12, 6, 4, 5], [0, 11, 5, 5], [6, 11, 4, 5], [11, 11, 5, 5]];
  for (var i = 0; i < stones.length; i++) {
    var s = stones[i];
    for (var y = s[1]; y < s[1] + s[3] && y < 16; y++)
      for (var x = s[0]; x < s[0] + s[2] && x < 16; x++) {
        var edge = (x === s[0] || y === s[1] || x === s[0] + s[2] - 1 || y === s[1] + s[3] - 1);
        p.set(x, y, edge ? p.pick(PAL.cobbleDark) : p.pick(PAL.cobbleLite));
      }
  }
}

function orePaint(p, cols) {
  stonePaint(p);
  var spots = [[3, 3], [10, 4], [5, 10], [11, 11], [7, 7]];
  for (var i = 0; i < spots.length; i++) {
    var x = spots[i][0], y = spots[i][1];
    p.set(x, y, cols[0]); p.set(x + 1, y, cols[1]); p.set(x, y + 1, cols[1]); p.set(x + 1, y + 1, cols[0]);
  }
}

function grassTopPaint(p, greens) { p.noise(greens); }

function grassSidePaint(p, greens) {
  dirtPaint(p);
  for (var x = 0; x < 16; x++) {
    var d = 2 + ((p.rnd() * 2) | 0);
    for (var y = 0; y < d; y++) p.set(x, y, p.pick(greens));
  }
}

function logSidePaint(p, cols) {
  for (var x = 0; x < 16; x++) {
    var c = p.pick(cols);
    for (var y = 0; y < 16; y++) {
      if (p.rnd() < 0.12) c = p.pick(cols);
      p.set(x, y, c);
    }
  }
}

function logTopPaint(p, bark, ring1, ring2) {
  p.noise(bark);
  p.rect(3, 3, 10, 10, ring1);
  p.rect(4, 4, 8, 8, ring2);
  p.rect(5, 5, 6, 6, ring1);
  p.rect(6, 6, 4, 4, ring2);
  p.rect(7, 7, 2, 2, ring1);
}

function leafPaint(p, greens, cutout) {
  p.clear();
  for (var y = 0; y < 16; y++) for (var x = 0; x < 16; x++) {
    if (cutout && p.rnd() < 0.14) continue;
    p.set(x, y, p.pick(greens));
  }
}

// --- blocks ---
tileDef('grass_top_plains', function (p) { grassTopPaint(p, PAL.grassPlains); });
tileDef('grass_top_forest', function (p) { grassTopPaint(p, PAL.grassForest); });
tileDef('grass_top_jungle', function (p) { grassTopPaint(p, PAL.grassJungle); });
tileDef('grass_side_plains', function (p) { grassSidePaint(p, PAL.grassPlains); });
tileDef('grass_side_forest', function (p) { grassSidePaint(p, PAL.grassForest); });
tileDef('grass_side_jungle', function (p) { grassSidePaint(p, PAL.grassJungle); });
tileDef('dirt', dirtPaint);
tileDef('stone', stonePaint);
tileDef('cobble', cobblePaint);
tileDef('mossy', function (p) { cobblePaint(p); for (var i = 0; i < 26; i++) p.set((p.rnd() * 16) | 0, (p.rnd() * 16) | 0, p.pick(['#5f7a3a', '#546d33', '#69884a'])); });
tileDef('bedrock', function (p) { p.noise(PAL.bedrock); });
tileDef('sand', function (p) { p.noise(PAL.sand); });
tileDef('sandstone_side', function (p) { p.noise(PAL.sand); p.hline(4, 0, 15, '#bfb37e'); p.hline(5, 0, 15, '#c9bd88'); p.hline(10, 0, 15, '#bfb37e'); p.hline(11, 0, 15, '#c9bd88'); });
tileDef('sandstone_top', function (p) { p.noise(PAL.sand); p.rect(1, 1, 14, 14, '#e0d7a6'); });
tileDef('gravel', function (p) { p.noise(PAL.gravel); });
tileDef('clay', function (p) { p.noise(PAL.clay); });
tileDef('log_oak', function (p) { logSidePaint(p, PAL.logOak); });
tileDef('log_oak_top', function (p) { logTopPaint(p, PAL.logOak, '#b8945f', '#8f6f42'); });
tileDef('log_birch', function (p) { logSidePaint(p, PAL.birch); for (var i = 0; i < 7; i++) { var x = (p.rnd() * 14) | 0, y = (p.rnd() * 15) | 0; p.rect(x, y, 2, 1, '#2b2b26'); } });
tileDef('log_birch_top', function (p) { logTopPaint(p, PAL.birch, '#c9c4b6', '#a8a396'); });
tileDef('log_spruce', function (p) { logSidePaint(p, PAL.spruce); });
tileDef('log_spruce_top', function (p) { logTopPaint(p, PAL.spruce, '#8a6a44', '#6a5033'); });
tileDef('log_jungle', function (p) { logSidePaint(p, PAL.jungle); });
tileDef('log_jungle_top', function (p) { logTopPaint(p, PAL.jungle, '#a5824f', '#7d6238'); });
tileDef('planks', planksPaint);
tileDef('leaves_oak', function (p) { leafPaint(p, PAL.leafOak, true); });
tileDef('leaves_oak_fast', function (p) { leafPaint(p, PAL.leafOak, false); });
tileDef('leaves_birch', function (p) { leafPaint(p, PAL.leafBirch, true); });
tileDef('leaves_birch_fast', function (p) { leafPaint(p, PAL.leafBirch, false); });
tileDef('leaves_spruce', function (p) { leafPaint(p, PAL.leafSpruce, true); });
tileDef('leaves_spruce_fast', function (p) { leafPaint(p, PAL.leafSpruce, false); });
tileDef('leaves_jungle', function (p) { leafPaint(p, PAL.leafJungle, true); });
tileDef('leaves_jungle_fast', function (p) { leafPaint(p, PAL.leafJungle, false); });
tileDef('water', function (p) { p.noise(PAL.water); for (var i = 0; i < 6; i++) { var y = (p.rnd() * 15) | 0, x = (p.rnd() * 10) | 0; p.hline(y, x, x + 4, '#4a70dd'); } });
tileDef('lava', function (p) { p.noise(PAL.lava); for (var i = 0; i < 8; i++) { var x = (p.rnd() * 12) | 0, y = (p.rnd() * 12) | 0; p.rect(x, y, 3, 2, '#f7c33a'); } p.speckle('#8a3006', 6); });
tileDef('glass', function (p) { p.clear(); p.c.strokeStyle = '#c8dfe8'; p.c.lineWidth = 1; p.c.strokeRect(0.5, 0.5, 15, 15); p.set(3, 2, '#e8f5fa'); p.set(4, 3, '#e8f5fa'); p.set(2, 3, '#e8f5fa'); p.set(11, 12, '#dcedf2'); p.set(12, 11, '#dcedf2'); });
tileDef('coal_ore', function (p) { orePaint(p, ['#2f2f2f', '#191919']); });
tileDef('iron_ore', function (p) { orePaint(p, ['#d8af93', '#af8e77']); });
tileDef('gold_ore', function (p) { orePaint(p, ['#fcee4b', '#d9a521']); });
tileDef('diamond_ore', function (p) { orePaint(p, ['#63e7e0', '#31c3bd']); });
tileDef('redstone_ore', function (p) { orePaint(p, ['#ff2020', '#c40000']); });
tileDef('bricks', function (p) { p.fill('#c5b7a8'); var bd = ['#96422f', '#8d3c2a', '#a04a35']; for (var r = 0; r < 4; r++) { var off = (r % 2) * 4; for (var b = -1; b < 3; b++) { var x = b * 8 + off; for (var y = r * 4; y < r * 4 + 3; y++) for (var xx = x; xx < x + 7; xx++) { if (xx < 0 || xx > 15) continue; p.set(xx, y, p.pick(bd)); } } } });
tileDef('stonebrick', function (p) { stonePaint(p); p.c.strokeStyle = '#5a5a5a'; p.c.strokeRect(0.5, 0.5, 15, 15); p.hline(7, 0, 15, '#5f5f5f'); p.vline(7, 8, 15, '#5f5f5f'); p.vline(7, 0, 6, '#5f5f5f'); p.hline(7, 0, 15, '#5f5f5f'); });
tileDef('obsidian', function (p) { p.noise(PAL.obsidian); p.speckle('#3d2c58', 7); });
tileDef('quartz', function (p) { p.noise(PAL.quartz); p.hline(5, 2, 13, '#d8d4cc'); p.hline(11, 2, 13, '#d8d4cc'); });
tileDef('glowstone', function (p) { p.noise(PAL.glow); for (var i = 0; i < 8; i++) { var x = (p.rnd() * 13) | 0, y = (p.rnd() * 13) | 0; p.rect(x, y, 3, 3, p.pick(['#fff3b0', '#ffe98a', '#e8b64f'])); } });
tileDef('crafting_top', function (p) { planksPaint(p); p.c.strokeStyle = '#5c4626'; p.c.strokeRect(0.5, 0.5, 15, 15); p.rect(7, 1, 1, 14, '#6b5433'); p.rect(1, 7, 14, 1, '#6b5433'); });
tileDef('crafting_side', function (p) { planksPaint(p); p.rect(2, 2, 5, 5, '#c9a86a'); p.rect(3, 3, 3, 3, '#8a6a38'); p.rect(9, 3, 5, 4, '#b5925a'); p.rect(10, 4, 3, 2, '#6b5433'); });
tileDef('furnace_side', function (p) { cobblePaint(p); });
tileDef('furnace_front', function (p) { cobblePaint(p); p.rect(4, 8, 8, 6, '#1c1c1c'); p.rect(5, 9, 6, 4, '#2e2e2e'); });
tileDef('furnace_lit', function (p) { cobblePaint(p); p.rect(4, 8, 8, 6, '#1c1c1c'); p.rect(5, 9, 6, 4, '#e87e1e'); p.rect(6, 10, 4, 3, '#f7c33a'); p.set(7, 9, '#f7c33a'); });
tileDef('chest_front', function (p) { p.noise(['#a06a2c', '#96622a', '#aa7333']); p.c.strokeStyle = '#5c3d18'; p.c.strokeRect(0.5, 0.5, 15, 15); p.hline(6, 1, 14, '#5c3d18'); p.rect(6, 5, 4, 4, '#8a8a8a'); p.rect(7, 6, 2, 2, '#4a4a4a'); });
tileDef('chest_side', function (p) { p.noise(['#a06a2c', '#96622a', '#aa7333']); p.c.strokeStyle = '#5c3d18'; p.c.strokeRect(0.5, 0.5, 15, 15); p.hline(6, 1, 14, '#5c3d18'); });
tileDef('chest_top', function (p) { p.noise(['#a06a2c', '#96622a', '#aa7333']); p.c.strokeStyle = '#5c3d18'; p.c.strokeRect(0.5, 0.5, 15, 15); });
tileDef('bookshelf', function (p) { planksPaint(p); p.rect(0, 2, 16, 5, '#3d2e18'); p.rect(0, 9, 16, 5, '#3d2e18'); var bookCols = ['#a03030', '#3a5f9e', '#3f8a4a', '#a08a2e', '#7a4a9e', '#a06a2c']; for (var s = 0; s < 2; s++) { var x = 1; while (x < 15) { var w = 1 + ((p.rnd() * 2) | 0); for (var y = 3 + s * 7; y < 6 + s * 7; y++) p.rect(x, y, w, 3, p.pick(bookCols)); x += w + 1; } } });
tileDef('tnt_side', function (p) { p.noise(PAL.tnt); p.rect(0, 5, 16, 6, '#e8e2d5'); var marks = [[2, 6], [6, 6], [10, 6]]; for (var i = 0; i < 3; i++) { p.rect(marks[i][0], 6, 3, 4, '#1a1a1a'); p.rect(marks[i][0] + 1, 7, 1, 2, '#e8e2d5'); } });
tileDef('tnt_top', function (p) { p.noise(PAL.tnt); p.rect(4, 4, 8, 8, '#e8e2d5'); p.rect(6, 6, 4, 4, '#1a1a1a'); p.set(7, 7, '#e8e2d5'); });
tileDef('farmland_dry', function (p) { p.noise(['#6a4e2e', '#5f4628', '#73552f']); for (var y = 1; y < 16; y += 4) p.hline(y, 0, 15, '#4e3a20'); });
tileDef('farmland_wet', function (p) { p.noise(['#4e3a22', '#442f1a', '#544024']); for (var y = 1; y < 16; y += 4) p.hline(y, 0, 15, '#362612'); });
tileDef('wool_white', function (p) { p.noise(PAL.woolWhite); });
function woolDef(name, cols) { tileDef('wool_' + name, function (p) { p.noise(cols); p.speckle(cols[2] || cols[0], 10); }); }
woolDef('red', ['#b02e26', '#a52a22', '#bb382e']);
woolDef('yellow', ['#f1c417', '#e5b90f', '#f7d24a']);
woolDef('green', ['#4a7a28', '#427123', '#558830']);
woolDef('blue', ['#3557a8', '#2f4f9e', '#3f63b5']);
woolDef('black', ['#1f1f21', '#1a1a1c', '#262629']);
woolDef('brown', ['#6a4a2a', '#604225', '#755430']);

// --- flat sprites (plants etc) ---
tileDef('torch', function (p) { p.clear(); p.vline(7, 6, 15, '#6b5433'); p.vline(8, 6, 15, '#5a4527'); p.rect(7, 4, 2, 2, '#f7d67c'); p.set(7, 3, '#fff3b0'); p.set(8, 3, '#e87e1e'); });
tileDef('ladder', function (p) { p.clear(); p.vline(2, 0, 15, '#9c7f4e'); p.vline(3, 0, 15, '#8b7043'); p.vline(12, 0, 15, '#9c7f4e'); p.vline(13, 0, 15, '#8b7043'); for (var y = 1; y < 16; y += 4) { p.rect(2, y, 12, 1, '#a5875a'); } });
tileDef('door_upper', function (p) { planksPaint(p); p.c.strokeStyle = '#5c4626'; p.c.strokeRect(0.5, 0.5, 15, 15); p.rect(3, 3, 4, 4, '#c8dfe8'); p.rect(4, 4, 2, 2, '#a8c4d0'); });
tileDef('door_lower', function (p) { planksPaint(p); p.c.strokeStyle = '#5c4626'; p.c.strokeRect(0.5, 0.5, 15, 15); p.rect(10, 7, 2, 2, '#4a4a4a'); });
tileDef('sapling', function (p) { p.clear(); p.vline(7, 9, 15, '#6b5433'); for (var i = 0; i < 20; i++) { var x = 4 + ((p.rnd() * 8) | 0), y = 2 + ((p.rnd() * 7) | 0); p.set(x, y, p.pick(PAL.leafOak)); } });
tileDef('poppy', function (p) { p.clear(); p.vline(7, 8, 15, '#3f8a2e'); p.set(5, 10, '#3f8a2e'); p.set(9, 12, '#3f8a2e'); p.rect(5, 3, 6, 5, '#c42222'); p.rect(6, 2, 4, 2, '#d63a3a'); p.rect(7, 5, 2, 2, '#1a1a1a'); });
tileDef('dandelion', function (p) { p.clear(); p.vline(7, 8, 15, '#3f8a2e'); p.set(5, 11, '#3f8a2e'); p.rect(5, 3, 6, 5, '#f1c417'); p.rect(6, 4, 4, 3, '#f7d24a'); });
tileDef('tallgrass', function (p) { p.clear(); for (var i = 0; i < 7; i++) { var x = 2 + i * 2, h = 5 + ((p.rnd() * 7) | 0); for (var y = 15; y > 15 - h; y--) p.set(x + ((p.rnd() < 0.3) ? 1 : 0), y, p.pick(PAL.grassPlains)); } });
tileDef('sugarcane', function (p) { p.clear(); for (var x = 3; x < 14; x += 5) { p.vline(x, 0, 15, '#8ec44e'); p.vline(x + 1, 0, 15, '#7ab53e'); p.set(x, 4, '#5f9e3c'); p.set(x + 1, 9, '#5f9e3c'); p.set(x, 14, '#5f9e3c'); } });
tileDef('cactus_side', function (p) { p.noise(['#5e8a3c', '#578238', '#68963f']); for (var x = 1; x < 16; x += 4) p.vline(x, 0, 15, '#3f6b28'); for (var i = 0; i < 8; i++) p.set((p.rnd() * 16) | 0, (p.rnd() * 16) | 0, '#d8e8c0'); });
tileDef('cactus_top', function (p) { p.noise(['#5e8a3c', '#578238']); p.rect(2, 2, 12, 12, '#68963f'); p.rect(4, 4, 8, 8, '#7aa847'); });
tileDef('mushroom_red', function (p) { p.clear(); p.rect(6, 9, 4, 6, '#d8d0c0'); p.rect(3, 4, 10, 5, '#c42222'); p.rect(4, 3, 8, 2, '#d63a3a'); p.set(5, 5, '#e8e2d5'); p.set(9, 4, '#e8e2d5'); p.set(11, 6, '#e8e2d5'); });
tileDef('mushroom_brown', function (p) { p.clear(); p.rect(6, 9, 4, 6, '#d8d0c0'); p.rect(4, 4, 8, 5, '#8a6a4a'); p.rect(5, 3, 6, 2, '#9a7a55'); });
tileDef('wheat_0', function (p) { p.clear(); for (var x = 2; x < 16; x += 4) { p.vline(x, 12, 15, '#4a8a2a'); } });
tileDef('wheat_1', function (p) { p.clear(); for (var x = 2; x < 16; x += 4) { p.vline(x, 8, 15, '#5f9e3c'); p.set(x, 7, '#6fae48'); } });
tileDef('wheat_2', function (p) { p.clear(); for (var x = 2; x < 16; x += 3) { p.vline(x, 5, 15, '#8fb03e'); p.rect(x - 1, 3, 3, 4, '#a8be4a'); } });
tileDef('wheat_3', function (p) { p.clear(); for (var x = 1; x < 16; x += 3) { p.vline(x, 3, 15, '#c4a63e'); p.rect(x - 1, 0, 3, 6, '#dcc452'); } });
tileDef('fire_0', function (p) { p.clear(); for (var x = 0; x < 16; x++) { var h = 6 + ((p.rnd() * 9) | 0); for (var y = 15; y > 15 - h; y--) { var c = y > 10 ? (p.rnd() < 0.5 ? '#e87e1e' : '#d96514') : (p.rnd() < 0.5 ? '#f7c33a' : '#e87e1e'); p.set(x, y, c); } } });
tileDef('fire_1', function (p) { p.clear(); for (var x = 0; x < 16; x++) { var h = 5 + ((p.rnd() * 10) | 0); for (var y = 15; y > 15 - h; y--) { var c = y > 11 ? '#c44c0d' : '#f2a327'; p.set(x, y, c); } } });
tileDef('bed_top_head', function (p) { p.noise(['#e8e2d5', '#ded8ca']); p.rect(0, 0, 16, 2, '#a06a2c'); });
tileDef('bed_top_foot', function (p) { p.noise(['#a2231d', '#991f19', '#ab2a23']); });
tileDef('bed_side', function (p) { p.rect(0, 0, 16, 3, '#a2231d'); p.rect(0, 3, 16, 4, '#6b5433'); p.hline(0, 0, 15, '#8a6a38'); });
tileDef('rs_wire', function (p) { p.clear(); p.rect(5, 5, 6, 6, '#a80000'); p.rect(6, 4, 4, 8, '#c42222'); p.rect(4, 6, 8, 4, '#c42222'); });
tileDef('rs_torch', function (p) { p.clear(); p.vline(7, 6, 15, '#6b5433'); p.vline(8, 6, 15, '#5a4527'); p.rect(7, 4, 2, 2, '#d63a3a'); p.set(7, 3, '#f76b6b'); });
tileDef('cake_top', function (p) { p.noise(['#f0e6d2', '#e8dcc4']); for (var i = 0; i < 6; i++) p.set((p.rnd() * 16) | 0, (p.rnd() * 16) | 0, '#c42222'); });
tileDef('cake_side', function (p) { p.noise(['#f0e6d2', '#e8dcc4']); p.hline(0, 0, 15, '#d8ccb2'); p.rect(0, 12, 16, 4, '#c9a86a'); for (var i = 0; i < 5; i++) p.set((p.rnd() * 16) | 0, 4 + ((p.rnd() * 6) | 0), '#c42222'); });

// --- sky / misc quads ---
tileDef('sun', function (p) { p.fill('#fdf4a8'); p.rect(2, 2, 12, 12, '#fffbe0'); });
tileDef('moon', function (p) { p.fill('#dadce4'); p.rect(2, 2, 12, 12, '#e8eaf2'); p.set(4, 5, '#b8bcc8'); p.set(10, 9, '#b8bcc8'); p.set(6, 11, '#b8bcc8'); p.set(11, 4, '#b8bcc8'); });

// --- destroy stages ---
for (var st = 0; st < 10; st++) {
  (function (stage) {
    tileDef('destroy_' + stage, function (p) {
      p.clear();
      var r = mulberry32(strSeed('destroy' + stage));
      var cracks = 2 + stage * 2;
      for (var i = 0; i < cracks; i++) {
        var x = (r() * 16) | 0, y = (r() * 16) | 0, len = 3 + ((r() * (2 + stage)) | 0);
        var dir = (r() * 4) | 0;
        for (var j = 0; j < len; j++) {
          p.set(x, y, 'rgba(20,20,20,0.85)');
          if (dir === 0) x += 1; else if (dir === 1) x -= 1; else if (dir === 2) y += 1; else y -= 1;
          if (r() < 0.4) { if (dir === 0 || dir === 1) y += r() < 0.5 ? 1 : -1; else x += r() < 0.5 ? 1 : -1; }
        }
      }
    });
  })(st);
}

// ---------- item sprites (pixel art) ----------
// sprite grid chars: '.'=empty, others = palette key
var ITEM_SPRITES = {
  stick: ["................", "..........hh....", ".........hhh....", "........hhh.....", ".......hhh......", "......hhh.......", ".....hhh........", "....hhh.........", "...hhh..........", "..hhh...........", ".hh.............", "................", "................", "................", "................", "................"],
  coal: ["................", "................", "................", ".....aaaa.......", "....abbaaa......", "...aabbbbaa.....", "...abbbbbaa.....", "..aabbbbbaa.....", "..abbbbbbaa.....", "...abbbbaa......", "....aaaaa.......", "................", "................", "................", "................", "................"],
  iron_ingot: ["................", "................", "................", "...gggggggg.....", "..ghhhhhhgg.....", ".ghhhhhhhhg.....", ".ghhhhhhhhg.....", "..gghhhggg......", "...gggggg.......", "................", "................", "................", "................", "................", "................", "................"],
  gold_ingot: null, // palette swap of iron_ingot
  diamond: ["................", "................", "................", "....cccccc......", "...cdddddcc.....", "..cddcccdccc....", "..cdcc..cccc....", "..cccc..cccc....", "...cc....cc.....", "................", "................", "................", "................", "................", "................", "................"],
  flint: ["................", "................", "................", "......aaaa......", "....aaaaaa......", "...aaaaabba.....", "..aaaabbbaa.....", "..aabbbbaa......", "...aaaaa........", "................", "................", "................", "................", "................", "................", "................"],
  string: ["................", "................", "..cc......cc....", "...cc....cc.....", "....cc..cc......", ".....cccc.......", "......cc........", ".....cc.cc......", "....cc...cc.....", "...cc.....cc....", "..cc.......cc...", "................", "................", "................", "................", "................"],
  feather: ["................", "..........cc....", ".........ccc....", "........cccc....", ".......cccc.....", "......cccc......", ".....cccc..c....", "....cccc........", "...cccc.........", "..ccc...........", "..h.............", "..h.............", "................", "................", "................", "................"],
  wheat_item: ["................", "................", "..c..c..c..c....", "..c..c..c..c....", "..dc.dc.dc.dc...", "..dc.dc.dc.dc...", "..c..c..c..c....", "..c..c..c..c....", "...c.c.c.c.c....", "...c.c.c.c.c....", "....ccc.ccc.....", ".....h...h......", "................", "................", "................", "................"],
  seeds: ["................", "................", "................", "................", "....a..a..a.....", "...aa.aa.aa.....", "....a..a..a.....", "..a..a..a.......", "...aa.aa........", "....a..a..a.....", "................", "................", "................", "................", "................", "................"],
  bread: ["................", "................", "................", "................", "...bbbbbbbb.....", "..bccccccbb.....", ".bcccccccbb.....", ".bcccccccbb.....", ".bccccccccb.....", "..bbbbbbbb......", "................", "................", "................", "................", "................", "................"],
  apple: ["................", "........h.......", ".......h........", "....aa.aa.......", "...aaaaaaa......", "..aabbaabaa.....", "..abbaabbaa.....", "..abbbbbbaa.....", "..abbbbbbaa.....", "...abbbbaa......", "....aaaaa.......", "................", "................", "................", "................", "................"],
  egg: ["................", "................", "................", "......aaaa......", ".....aabbaa.....", "....aabbbbaa....", "....abbbbba.....", "....abbbbba.....", ".....abbbba.....", "......aaaa......", "................", "................", "................", "................", "................", "................"],
  sugar: ["................", "................", "................", "................", "......aaaa......", ".....abbbba.....", "....abbbbbba....", "...abbbbbbbba...", "...abbbbbbbba...", "....aaaaaaaa....", "................", "................", "................", "................", "................", "................"],
  paper: ["................", "................", "...cccccccc.....", "...caaaaaac.....", "...caaaaaac.....", "...caaaaaac.....", "...caaaaaac.....", "...caaaaaac.....", "...caaaaaac.....", "...cccccccc.....", "................", "................", "................", "................", "................", "................"],
  book: ["................", "................", "...bbbbbcccc....", "...bcccccccc....", "...bcccccccc....", "...bcccccccc....", "...bcccccccc....", "...bcccccccc....", "...bcccccccc....", "...bbbbbbccc....", "................", "................", "................", "................", "................", "................"],
  bucket: ["................", "................", "...c......c.....", "...c......c.....", "....c....c......", "....cccccc......", "....cccccc......", ".....cccc.......", ".....cccc.......", "....cccccc......", "................", "................", "................", "................", "................", "................"],
  water_bucket: null, milk_bucket: null,
  flintsteel: ["................", "................", ".....cccc.......", "....c....c......", "....c....c......", ".....cccc.......", "..........bb....", ".........bbba...", "........bbba....", ".......abba.....", "......aaab......", "................", "................", "................", "................", "................"],
  shears: ["................", "................", "...c......c.....", "...cc....cc.....", "....cc..cc......", ".....cccc.......", "......cc........", "......cc........", ".....cccc.......", "....dccccd......", "...dd.cc.dd.....", "................", "................", "................", "................", "................"],
  fishing_rod: ["................", "..........cc....", ".........cc.....", "........cc......", ".......cc.......", "......cc........", ".....cc.........", "....cc..........", "...cc...........", "..c.b...........", "....b...........", "...b............", "..b.............", "..b.............", "................", "................"],
  bow: ["................", "..........cc....", ".......cc.cc....", ".....cc...cc....", "....c......c....", "...c.......c....", "...c.......c....", "..c.........c...", "..c.........c...", "..c.........c...", "...c.......c....", "...c.......c....", "....cc....c.....", "......cccc......", "................", "................"],
  arrow: ["................", ".............aa.", "............aaa.", "...........baa..", "..........bb....", ".........bb.....", "........bb......", ".......bb.......", "......bb........", ".....bb.........", "....cc..........", "...ccc..........", "..ccc...........", "..cc............", "................", "................"],
  rotten_flesh: ["................", "................", "................", "....aaaa........", "...abbbbaa......", "..abbbbbbaa.....", "..baabaabbaa....", "...babbaabba....", "..abbaabbbaa....", "..aabbbbaaa.....", "...aaaaaa.......", "................", "................", "................", "................", "................"],
  bone: ["................", "............cc..", "...........cccc.", "..........cccc..", ".........cc.....", "........cc......", ".......cc.......", "......cc........", ".....cc.........", "....ccc.........", "...cccc.........", "...cc...........", "................", "................", "................", "................"],
  gunpowder: ["................", "................", "................", "................", "......aaaa......", ".....abbbba.....", "....abbbbbba....", "...abbbbbbbba...", "...abbbbbbbba...", "....aaaaaaaa....", "................", "................", "................", "................", "................", "................"],
  leather: ["................", "................", "...bbbbbbbbb....", "..baaaaaaaab....", "..baaaaaaaab....", "..baaaaaaaab....", "..baaaaaaaab....", "..baaaaaaaab....", "...bbbbbbbbb....", "................", "................", "................", "................", "................", "................", "................"],
  brick_item: ["................", "................", "................", "...aaaaaaaa.....", "...abbbbbba.....", "...abbbbbba.....", "...abbbbbba.....", "...aaaaaaaa.....", "................", "................", "................", "................", "................", "................", "................", "................"],
  clay_ball: ["................", "................", "................", "......aaaa......", ".....aabbaa.....", "....aabbbbaa....", "....abbbbbaa....", "....abbbbbaa....", ".....abbbba.....", "......aaaa......", "................", "................", "................", "................", "................", "................"],
  dye_red: null, dye_yellow: null, dye_green: null,
  bonemeal: ["................", "................", "................", "......cccc......", ".....cbbbbc.....", "....cbbbbbc.....", "....cbbbbbc.....", ".....cbbbbc.....", "......cccc......", "................", "................", "................", "................", "................", "................", "................"]
};

// tools: M=material head, S=stick
var TOOL_SPRITES = {
  pickaxe: ["................", "....MMMMMM......", "...MMMMMMMM.....", "..MM......MM....", "..MM...hh..MM...", ".......hh.......", "......hh........", "......hh........", ".....hh.........", ".....hh.........", "....hh..........", "....hh..........", "...hh...........", "...hh...........", "................", "................"],
  axe: ["................", ".....MMMM.......", "....MMMMMM......", "....MM..MMM.....", "....MM..hMM.....", "....MM.hMM......", ".......hM.......", "......hh........", "......hh........", ".....hh.........", ".....hh.........", "....hh..........", "....hh..........", "...hh...........", "................", "................"],
  shovel: ["................", "......MMMM......", ".....MMMMMM.....", ".....MMMMMM.....", "......MMMM......", "......hh........", "......hh........", ".....hh.........", ".....hh.........", "....hh..........", "....hh..........", "...hh...........", "...hh...........", "...h............", "................", "................"],
  sword: ["................", "..........MM....", ".........MMM....", "........MMM.....", ".......MMM......", "......MMM.......", ".....MMM........", "....MMM.........", "..h.MM..........", "..hhh...........", "...hh...........", "..hh.hh.........", ".hh...h.........", "................", "................", "................"],
  hoe: ["................", "....MMMMM.......", "...MM...MMM.....", "...MM....h......", "........hh......", ".......hh.......", ".......hh.......", "......hh........", "......hh........", ".....hh.........", ".....hh.........", "....hh..........", "....hh..........", "...hh...........", "................", "................"]
};

var MAT_COLORS = {
  wood: { M: '#9c7f4e', M2: '#8b7043' },
  stone: { M: '#828282', M2: '#6e6e6e' },
  iron: { M: '#d8d8d8', M2: '#b8b8b8' },
  gold: { M: '#f5d93c', M2: '#d9a521' },
  diamond: { M: '#4aedd9', M2: '#31c3bd' }
};

var ARMOR_SPRITES = {
  helmet: ["................", "................", "................", "....MMMMMM......", "...MMMMMMMM.....", "..MMM....MMM....", "..MM......MM....", "..MM......MM....", "................", "................", "................", "................", "................", "................", "................", "................"],
  chestplate: ["................", "................", "..MM......MM....", "..MMM....MMM....", "..MMMM..MMMM....", "..MMMMMMMMMM....", "..MMMMMMMMMM....", "..MMMMMMMMMM....", "..MMMMMMMMMM....", "...MMMMMMMM.....", "...MMMMMMMM.....", "................", "................", "................", "................", "................"],
  leggings: ["................", "................", "...MMMMMMMM.....", "...MMMMMMMM.....", "...MMMMMMMM.....", "...MMM..MMM.....", "...MMM..MMM.....", "...MMM..MMM.....", "...MMM..MMM.....", "...MMM..MMM.....", "...MMM..MMM.....", "................", "................", "................", "................", "................"],
  boots: ["................", "................", "................", "................", "................", "...MM...MMM.....", "...MM...MMM.....", "...MM...MMM.....", "...MMM..MMMM....", "...MMMM.MMMM....", "..MMMMMMMMMMM...", "................", "................", "................", "................", "................"]
};

var ARMOR_COLORS = {
  leather: { M: '#8a5a2a', M2: '#6b4520' },
  iron: { M: '#d8d8d8', M2: '#a8a8a8' },
  gold: { M: '#f5d93c', M2: '#c9971d' },
  diamond: { M: '#4aedd9', M2: '#31c3bd' }
};

var FOOD_SPRITES = {
  porkchop_raw: ["................", "................", "....aaaa........", "...aabbaa.......", "..aabbbbaa.cc...", "..abbbbbba.cc...", "..abbbbbba.cc...", "...abbbba.cc....", "....aaaa.cc.....", "........cc......", "................", "................", "................", "................", "................", "................"],
  beef_raw: ["................", "................", "....aaaa........", "...aabbbba......", "..aabbbbbaa.....", "..abbbbbbba.....", "..abbaabbba.....", "...abbbbbba.....", "....aaaaaa......", "................", "................", "................", "................", "................", "................", "................"],
  chicken_raw: ["................", "................", "................", "....aaaaa.......", "...aabbaaa......", "..aabbbbaa......", "..abbbbbba......", "..abbbbba.......", "...abbbba.......", "....aaaa........", "................", "................", "................", "................", "................", "................"],
  fish_raw: ["................", "................", "................", "..........ab....", ".......aaabb....", "....aaabbbb.....", "..aabbbbbbba....", "..abbbbbbbba....", "...aabbbbba.....", ".....aabba......", "................", "................", "................", "................", "................", "................"]
};
FOOD_SPRITES.porkchop_cooked = null; FOOD_SPRITES.beef_cooked = null; FOOD_SPRITES.chicken_cooked = null; FOOD_SPRITES.fish_cooked = null;

var SPRITE_PALETTES = {
  stick: { h: '#8b6a38', d: '#6b5433' },
  coal: { a: '#2f2f2f', b: '#191919' },
  iron_ingot: { g: '#8a8a8a', h: '#e8e8e8' },
  gold_ingot: { g: '#d9a521', h: '#f7e95c' },
  diamond: { c: '#31c3bd', d: '#7ef2e8' },
  flint: { a: '#3a3a3a', b: '#191919' },
  string: { c: '#e8e8e8' },
  feather: { c: '#f0f0f0', h: '#b8b8b8' },
  wheat_item: { c: '#c4a63e', d: '#dcc452', h: '#8a7430' },
  seeds: { a: '#5f9e3c' },
  bread: { b: '#a5762d', c: '#d8a856' },
  apple: { a: '#c42222', b: '#e85454', h: '#5a4527' },
  egg: { a: '#d8d4c8', b: '#f0ece0' },
  sugar: { a: '#e8e8e8', b: '#ffffff' },
  paper: { c: '#c8c4b8', a: '#f2f0e8' },
  book: { b: '#6b4520', c: '#e8e2d5' },
  bucket: { c: '#b8b8b8' },
  milk_bucket: { c: '#b8b8b8', w: '#f0f0f0' },
  flintsteel: { c: '#d8d8d8', b: '#3a3a3a', a: '#2a2a2a' },
  shears: { c: '#d8d8d8', d: '#e87e1e' },
  fishing_rod: { c: '#8b6a38', b: '#e8e8e8' },
  bow: { c: '#8b6a38' },
  arrow: { a: '#3a3a3a', b: '#8b6a38', c: '#e8e8e8' },
  rotten_flesh: { a: '#6a8a3a', b: '#8a5a2a' },
  bone: { c: '#e8e8dc' },
  gunpowder: { a: '#8a8a8a', b: '#4a4a4a' },
  leather: { b: '#6b4520', a: '#8a5a2a' },
  brick_item: { a: '#96422f', b: '#b05540' },
  clay_ball: { a: '#9aa3b0', b: '#b8c0ca' },
  dye_red: { a: '#c42222', b: '#e85454' },
  dye_yellow: { a: '#e5b90f', b: '#f7d24a' },
  dye_green: { a: '#4a7a28', b: '#6a9e3e' },
  bonemeal: { c: '#c8c4b8', b: '#f2f0e8' },
  door_item: { p: '#9c7f4e', q: '#6b5433', g: '#c8dfe8' },
  bed_item: { r: '#a2231d', w: '#e8e2d5', h: '#6b5433' },
  sign_item: { p: '#9c7f4e', q: '#6b5433' },
  porkchop_raw: { a: '#e8a0a0', b: '#f2c0c0', c: '#e8e2d5' },
  porkchop_cooked: { a: '#c88a4e', b: '#e0b06a', c: '#e8e2d5' },
  beef_raw: { a: '#b03030', b: '#d05a5a' },
  beef_cooked: { a: '#8a5230', b: '#b07850' },
  chicken_raw: { a: '#e8c8c0', b: '#f2dcd4' },
  chicken_cooked: { a: '#c88a4e', b: '#e0b06a' },
  fish_raw: { a: '#8a9aa8', b: '#b8c4cc' },
  fish_cooked: { a: '#a5824f', b: '#c9a86a' }
};

// extra hand-made sprites defined inline
ITEM_SPRITES.door_item = ["................", "..pppppppppp....", "..pqqqqqqqqp....", "..pqqqqqqqqp....", "..pq.gggg.qp....", "..pq.g..g.qp....", "..pq.gg.gg.qp....", "..pqqqqqqqqp....", "..pqqqqqqqqp....", "..pqqqqqqqqp....", "..pqqq..qqqp....", "..pqqq.cc.qqp....", "..pqqq.cc.qqp....", "..pqqqqqqqqp....", "..pppppppppp....", "................"];
ITEM_SPRITES.bed_item = ["................", "................", "................", "..rrrrrrrrr.....", "..rwwrrrrrr.....", "..rwwrrrrrr.....", "..rrrrrrrrr.....", "..rrrrrrrrr.....", "..hhhhhhhhh.....", "..h.......h.....", "..h.......h.....", "................", "................", "................", "................", "................"];
ITEM_SPRITES.sign_item = ["................", "..pppppppppp....", "..ppqqqqqqpp....", "..ppqqqqqqpp....", "..ppqqqqqqpp....", "..ppqqqqqqpp....", "..pppppppppp....", ".......qq.......", ".......qq.......", ".......qq.......", ".......qq.......", "................", "................", "................", "................", "................"];
ITEM_SPRITES.golden_apple = null; // palette swap of apple

function paintSprite(p, rows, pal) {
  p.clear();
  for (var y = 0; y < 16; y++) {
    var row = rows[y] || '';
    for (var x = 0; x < 16; x++) {
      var ch = row[x] || '.';
      if (ch === '.' || ch === ' ') continue;
      var col = pal[ch];
      if (col) p.set(x, y, col);
    }
  }
}

// ---------- build the atlas ----------
function texRGB(h) { h = h.replace('#', ''); return [parseInt(h.slice(0, 2), 16), parseInt(h.slice(2, 4), 16), parseInt(h.slice(4, 6), 16)]; }

function shiftAtlas(canvas, hs, ss, ls) {
  // HSL-ish shift for texture packs
  var ctx = canvas.getContext('2d');
  var img = ctx.getImageData(0, 0, canvas.width, canvas.height);
  var d = img.data;
  for (var i = 0; i < d.length; i += 4) {
    if (d[i + 3] === 0) continue;
    var r = d[i] / 255, g = d[i + 1] / 255, b = d[i + 2] / 255;
    var max = Math.max(r, g, b), min = Math.min(r, g, b);
    var l = (max + min) / 2, h2 = 0, s2 = 0;
    if (max !== min) {
      var dd = max - min;
      s2 = l > 0.5 ? dd / (2 - max - min) : dd / (max + min);
      if (max === r) h2 = ((g - b) / dd + (g < b ? 6 : 0));
      else if (max === g) h2 = (b - r) / dd + 2;
      else h2 = (r - g) / dd + 4;
      h2 /= 6;
    }
    h2 = (h2 + hs + 1) % 1;
    s2 = Math.max(0, Math.min(1, s2 * ss));
    l = Math.max(0, Math.min(1, l * ls));
    // hsl -> rgb
    var q = l < 0.5 ? l * (1 + s2) : l + s2 - l * s2;
    var pp = 2 * l - q;
    function hue2rgb(t) {
      if (t < 0) t += 1; if (t > 1) t -= 1;
      if (t < 1 / 6) return pp + (q - pp) * 6 * t;
      if (t < 1 / 2) return q;
      if (t < 2 / 3) return pp + (q - pp) * (2 / 3 - t) * 6;
      return pp;
    }
    d[i] = Math.round(hue2rgb(h2 + 1 / 3) * 255);
    d[i + 1] = Math.round(hue2rgb(h2) * 255);
    d[i + 2] = Math.round(hue2rgb(h2 - 1 / 3) * 255);
  }
  ctx.putImageData(img, 0, 0);
}

var TEX_PACKS = {
  vanilla: { hs: 0, ss: 1, ls: 1 },
  dusk: { hs: -0.06, ss: 1.05, ls: 0.78 },
  frost: { hs: 0.09, ss: 0.9, ls: 1.06 },
  autumn: { hs: -0.09, ss: 1.15, ls: 0.96 }
};

function buildAtlas() {
  var c = document.createElement('canvas');
  c.width = Tex.size; c.height = Tex.size;
  var ctx = c.getContext('2d');
  ctx.clearRect(0, 0, Tex.size, Tex.size);
  Tex.idx = {};
  Tex.canvas = c;
  var names = Object.keys(TILE_PAINTERS);
  var tc = document.createElement('canvas'); tc.width = 16; tc.height = 16;
  var tctx = tc.getContext('2d');
  for (var i = 0; i < names.length; i++) {
    var name = names[i];
    var tx = (i % Tex.tileN) * Tex.tile, ty = ((i / Tex.tileN) | 0) * Tex.tile;
    tctx.clearRect(0, 0, 16, 16);
    var p = new Painter(tctx, name);
    TILE_PAINTERS[name](p);
    ctx.drawImage(tc, 0, 0, 16, 16, tx, ty, 16, 16);
    Tex.idx[name] = i;
  }
  // item sprites
  function addSprite(name, rows, pal) {
    var i2 = Object.keys(TILE_PAINTERS).length + Object.keys(Tex.idx).length - names.length; // sequential index
    // simpler: use next free index
    var count = Tex._count++;
    var tx = (count % Tex.tileN) * Tex.tile, ty = ((count / Tex.tileN) | 0) * Tex.tile;
    tctx.clearRect(0, 0, 16, 16);
    var pp = new Painter(tctx, 'spr_' + name);
    paintSprite(pp, rows, pal);
    ctx.drawImage(tc, 0, 0, 16, 16, tx, ty, 16, 16);
    Tex.idx[name] = count;
  }
  Tex._count = names.length;
  var spr = Object.keys(ITEM_SPRITES);
  for (var s = 0; s < spr.length; s++) {
    var nm = spr[s];
    var rows = ITEM_SPRITES[nm];
    if (rows === null) continue; // palette swap, handled below
    addSprite(nm, rows, SPRITE_PALETTES[nm] || {});
  }
  // palette swaps
  function copySwap(srcName, dstName, swap) {
    if (Tex.idx[srcName] === undefined) return;
    var count = Tex._count++;
    var sidx = Tex.idx[srcName];
    var sx = (sidx % Tex.tileN) * Tex.tile, sy = ((sidx / Tex.tileN) | 0) * Tex.tile;
    var tx = (count % Tex.tileN) * Tex.tile, ty = ((count / Tex.tileN) | 0) * Tex.tile;
    var img = ctx.getImageData(sx, sy, 16, 16);
    var d = img.data;
    for (var i = 0; i < d.length; i += 4) {
      if (d[i + 3] === 0) continue;
      var key = (d[i] << 16) | (d[i + 1] << 8) | d[i + 2];
      var rep = swap[key];
      if (rep) { d[i] = rep[0]; d[i + 1] = rep[1]; d[i + 2] = rep[2]; }
    }
    ctx.putImageData(img, tx, ty);
    Tex.idx[dstName] = count;
  }
  copySwap('iron_ingot', 'gold_ingot', rgbMap({ g: '#c9971d', h: '#f7e95c' }));
  copySwap('apple', 'golden_apple', rgbMap({ a: '#f5d93c', b: '#f7e95c' }));
  copySwap('porkchop_raw', 'porkchop_cooked', rgbMap({ a: '#c88a4e', b: '#e0b06a' }));
  copySwap('beef_raw', 'beef_cooked', rgbMap({ a: '#8a5230', b: '#b07850' }));
  copySwap('chicken_raw', 'chicken_cooked', rgbMap({ a: '#c88a4e', b: '#e0b06a' }));
  copySwap('fish_raw', 'fish_cooked', rgbMap({ a: '#a5824f', b: '#c9a86a' }));
  copySwap('bucket', 'milk_bucket', {});
  // tools + armor per material
  for (var mat in MAT_COLORS) {
    for (var tool in TOOL_SPRITES) {
      addSprite(tool + '_' + mat, TOOL_SPRITES[tool], { M: MAT_COLORS[mat].M, S: '#8b6a38', h: '#8b6a38' });
    }
  }
  for (var am in ARMOR_COLORS) {
    for (var piece in ARMOR_SPRITES) {
      addSprite(piece + '_' + am, ARMOR_SPRITES[piece], ARMOR_COLORS[am]);
    }
  }
  // particle tiles
  tileParticles(addSprite);
  // texture pack post-process
  if (Tex.pack !== 'vanilla') {
    var pk = TEX_PACKS[Tex.pack] || TEX_PACKS.vanilla;
    shiftAtlas(c, pk.hs, pk.ss, pk.ls);
  }
  Tex.icons = {};
}

function rgbMap(map) {
  var out = {};
  for (var k in map) {
    var rgb = texRGB(map[k]);
    out[-1] = null;
    out[(rgb[0] << 16) | (rgb[1] << 8) | rgb[2]] = rgb;
  }
  return out;
}

function tileParticles(addSprite) {
  function spr(name, rows, pal) { addSprite(name, rows, pal); }
  spr('p_heart', ["................", "................", "................", "................", "................", "..aa..aa........", ".aabbaaba.......", ".abbbbaa........", ".abbbba.........", "..abba..........", "...aa...........", "................", "................", "................", "................", "................"], { a: '#c42222', b: '#e85454' });
  spr('p_smoke', ["................", "................", "................", "................", "....aaaa........", "...aabbaa.......", "..aabbbbba......", "..abbbbbba......", "..abbbbbba......", "...abbbba.......", "....aaaa........", "................", "................", "................", "................", "................"], { a: '#8a8a8a', b: '#5a5a5a' });
  spr('p_flame', ["................", "................", "................", "................", "................", "......bb........", ".....bbba.......", "....bbbaa.......", "....bbaa........", ".....aa.........", "................", "................", "................", "................", "................", "................"], { a: '#f7c33a', b: '#e87e1e' });
  spr('p_xp', ["................", "................", "................", "................", "................", "......aa........", ".....abba.......", "....abbbba......", "....abbbba......", ".....abba.......", "......aa........", "................", "................", "................", "................", "................"], { a: '#7ef23a', b: '#c4f23a' });
  spr('p_splash', ["................", "................", "................", "................", "......a.........", ".....aba........", ".....aba........", "....aabaa.......", "....aaaaa.......", ".....aaa........", "................", "................", "................", "................", "................", "................"], { a: '#6a9ee0', b: '#a8c8f0' });
  spr('p_spark', ["................", "................", "................", "................", "......a.........", ".....aca........", "..a..aba..a.....", "...acabaca......", "....abbba.......", "...acabaca......", "..a..aba..a.....", ".....aca........", "......a.........", "................", "................", "................"], { a: '#fff3b0', b: '#f7c33a', c: '#e87e1e' });
  spr('p_crit', ["................", "................", "................", "................", "...a........a...", "....a......a....", ".....baaaab.....", "......baab......", "......baab......", ".....baaaab.....", "....a......a....", "...a........a...", "................", "................", "................", "................"], { a: '#e8e8e8', b: '#8a8a8a' });
}

// UV lookup with inset to avoid bleeding
Tex.uv = function (name) {
  var i = this.idx[name];
  if (i === undefined) i = this.idx['stone'];
  var n = this.tileN, t = this.tile;
  var u0 = (i % n) * t + 0.35, v0 = ((i / n) | 0) * t + 0.35;
  var u1 = u0 + t - 0.7, v1 = v0 + t - 0.7;
  return [u0 / this.size, v0 / this.size, u1 / this.size, v1 / this.size];
};
Tex.tileIdx = function (name) {
  var i = this.idx[name];
  return i === undefined ? this.idx['stone'] : i;
};

// ---------- isometric block icons ----------
function darkenTile(name, f) {
  var i = Tex.tileIdx(name);
  var sx = (i % Tex.tileN) * Tex.tile, sy = ((i / Tex.tileN) | 0) * Tex.tile;
  var c = document.createElement('canvas'); c.width = 16; c.height = 16;
  var cx = c.getContext('2d');
  cx.drawImage(Tex.canvas, sx, sy, 16, 16, 0, 0, 16, 16);
  cx.globalCompositeOperation = 'source-atop';
  cx.fillStyle = 'rgba(0,0,0,' + f + ')';
  cx.fillRect(0, 0, 16, 16);
  return c;
}

// Generic cube icon: top tile, side tiles (left/right)
Tex.cubeIcon = function (topName, sideName, size) {
  size = size || 48;
  var c = document.createElement('canvas'); c.width = size; c.height = size;
  var ctx = c.getContext('2d');
  ctx.imageSmoothingEnabled = false;
  var s = size / 48;
  var top = this.imgFor(topName), left = darkenTile(sideName, 0.36), right = darkenTile(sideName, 0.16);
  // top face: A(24,2) B(46,13) C(24,24) D(2,13)
  ctx.save();
  ctx.setTransform(22 / 16 * s, 11 / 16 * s, -22 / 16 * s, 11 / 16 * s, 24 * s, 2 * s);
  ctx.drawImage(top, 0, 0);
  ctx.restore();
  // left face: D(2,13) C(24,24) C'(24,46) D'(2,35)
  ctx.save();
  ctx.setTransform(22 / 16 * s, 11 / 16 * s, 0, 22 / 16 * s, 2 * s, 13 * s);
  ctx.drawImage(left, 0, 0);
  ctx.restore();
  // right face: C(24,24) B(46,13) B'(46,35) C'(24,46)
  ctx.save();
  ctx.setTransform(22 / 16 * s, -11 / 16 * s, 0, 22 / 16 * s, 24 * s, 24 * s);
  ctx.drawImage(right, 0, 0);
  ctx.restore();
  return c;
};

Tex.imgFor = function (name) {
  var i = this.tileIdx(name);
  var c = document.createElement('canvas'); c.width = 16; c.height = 16;
  c.getContext('2d').drawImage(this.canvas, (i % this.tileN) * 16, ((i / this.tileN) | 0) * 16, 16, 16, 0, 0, 16, 16);
  return c;
};

// flat sprite icon (items, plants, torches)
Tex.spriteIcon = function (name, size) {
  size = size || 48;
  var c = document.createElement('canvas'); c.width = size; c.height = size;
  var ctx = c.getContext('2d');
  ctx.imageSmoothingEnabled = false;
  var i = this.tileIdx(name);
  ctx.drawImage(this.canvas, (i % this.tileN) * 16, ((i / this.tileN) | 0) * 16, 16, 16, 0, 0, size, size);
  return c;
};

window.Tex = Tex;
window.buildAtlas = buildAtlas;
window.TEX_PACKS = TEX_PACKS;

</script>
<script>
// ============================================================
// audio.js — WebAudio synthesized SFX + generative ambient music
// All audio is generated procedurally (no samples).
// ============================================================
'use strict';

var SND = {
  ctx: null,
  sfx: null, mus: null,
  echoIn: null,        // shared delay input for melody notes
  noiseBuf: null,
  musicOn: false,
  musicTimer: null,
  musicMode: 'menu',
  _step: 0
};

SND.init = function () {
  if (SND.ctx) return;
  try {
    var AC = window.AudioContext || window.webkitAudioContext;
    SND.ctx = new AC();
  } catch (e) { return; }
  var c = SND.ctx;
  SND.sfx = c.createGain(); SND.sfx.gain.value = 0.8; SND.sfx.connect(c.destination);
  SND.mus = c.createGain(); SND.mus.gain.value = 0.45; SND.mus.connect(c.destination);
  // ONE shared echo for melody notes (created once, never discarded —
  // per-note delay networks used to pile up until audio died)
  var dl = c.createDelay(1.0);
  dl.delayTime.value = 0.45;
  var fb = c.createGain(); fb.gain.value = 0.32;
  var wet = c.createGain(); wet.gain.value = 0.5;
  SND.echoIn = c.createGain();
  SND.echoIn.connect(dl); dl.connect(fb); fb.connect(dl);
  dl.connect(wet); wet.connect(SND.mus);
  // shared noise buffer
  var len = c.sampleRate;
  SND.noiseBuf = c.createBuffer(1, len, c.sampleRate);
  var d = SND.noiseBuf.getChannelData(0);
  for (var i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
};

SND.setVolumes = function (sfxV, musV) {
  if (!SND.ctx) return;
  SND.sfx.gain.value = sfxV;
  SND.mus.gain.value = musV;
};

function now() { return SND.ctx.currentTime; }

function noise(t0, dur, vol, type, freq, q, sweepTo) {
  var c = SND.ctx;
  var src = c.createBufferSource();
  src.buffer = SND.noiseBuf;
  src.loop = true;
  var f = c.createBiquadFilter();
  f.type = type || 'lowpass'; f.frequency.value = freq || 1000; f.Q.value = q || 0.8;
  if (sweepTo) f.frequency.exponentialRampToValueAtTime(Math.max(30, sweepTo), t0 + dur);
  var g = c.createGain();
  g.gain.setValueAtTime(Math.max(0.0001, vol), t0);
  g.gain.exponentialRampToValueAtTime(0.001, t0 + dur);
  src.connect(f); f.connect(g); g.connect(SND.sfx);
  src.start(t0); src.stop(t0 + dur + 0.02);
  src.onended = function () { try { src.disconnect(); f.disconnect(); g.disconnect(); } catch (e) {} };
}

function tone(t0, dur, vol, type, f0, f1, dest) {
  var c = SND.ctx;
  var o = c.createOscillator();
  o.type = type || 'sine';
  o.frequency.setValueAtTime(f0, t0);
  if (f1) o.frequency.exponentialRampToValueAtTime(Math.max(20, f1), t0 + dur);
  var g = c.createGain();
  g.gain.setValueAtTime(0.0001, t0);
  g.gain.exponentialRampToValueAtTime(Math.max(0.0001, vol), t0 + Math.min(0.02, dur * 0.2));
  g.gain.exponentialRampToValueAtTime(0.001, t0 + dur);
  o.connect(g); g.connect(dest || SND.sfx);
  o.start(t0); o.stop(t0 + dur + 0.02);
  o.onended = function () { try { o.disconnect(); g.disconnect(); } catch (e) {} };
  return o;
}

// named SFX
SND.play = function (name, opt) {
  if (!SND.ctx || SND.ctx.state === 'suspended') { if (SND.ctx) SND.ctx.resume(); }
  if (!SND.ctx) return;
  opt = opt || {};
  var t = now() + 0.001;
  var v = opt.vol !== undefined ? opt.vol : 1;
  var r = 0.9 + Math.random() * 0.2; // pitch variance
  switch (name) {
    case 'click': tone(t, 0.045, 0.25 * v, 'square', 760 * r); break;
    case 'click2': tone(t, 0.045, 0.25 * v, 'square', 520 * r); break;
    case 'back': tone(t, 0.06, 0.22 * v, 'square', 340); break;
    case 'pop': tone(t, 0.09, 0.3 * v, 'sine', 380 * r, 700 * r); break;
    case 'dig_stone': noise(t, 0.1, 0.35 * v, 'lowpass', 700 * r); break;
    case 'dig_dirt': noise(t, 0.1, 0.3 * v, 'lowpass', 380 * r); break;
    case 'dig_grass': noise(t, 0.09, 0.25 * v, 'lowpass', 520 * r); break;
    case 'dig_sand': noise(t, 0.09, 0.22 * v, 'bandpass', 1800 * r, 1.2); break;
    case 'dig_wood': noise(t, 0.1, 0.3 * v, 'bandpass', 300 * r, 2); tone(t, 0.06, 0.1 * v, 'triangle', 160 * r); break;
    case 'dig_glass': noise(t, 0.12, 0.3 * v, 'highpass', 2800 * r); tone(t, 0.1, 0.12 * v, 'sine', 1900 * r, 900); break;
    case 'break_glass': noise(t, 0.25, 0.4 * v, 'highpass', 2400); tone(t, 0.2, 0.15 * v, 'sine', 2200, 600); break;
    case 'place': tone(t, 0.07, 0.3 * v, 'sine', 95 * r, 60); noise(t, 0.05, 0.18 * v, 'lowpass', 900); break;
    case 'step_stone': noise(t, 0.05, 0.12 * v, 'lowpass', 650 * r); break;
    case 'step_dirt': noise(t, 0.05, 0.1 * v, 'lowpass', 340 * r); break;
    case 'step_grass': noise(t, 0.05, 0.09 * v, 'lowpass', 480 * r); break;
    case 'step_sand': noise(t, 0.05, 0.08 * v, 'bandpass', 1500 * r, 1.5); break;
    case 'step_wood': noise(t, 0.05, 0.1 * v, 'bandpass', 280 * r, 2); break;
    case 'hurt': tone(t, 0.16, 0.4 * v, 'sawtooth', 240 * r, 110); break;
    case 'die': tone(t, 0.55, 0.45 * v, 'sawtooth', 220, 45); noise(t, 0.4, 0.2 * v, 'lowpass', 500); break;
    case 'eat': for (var i = 0; i < 3; i++) noise(t + i * 0.16, 0.08, 0.3 * v, 'lowpass', 420 + Math.random() * 200); break;
    case 'burp': tone(t, 0.22, 0.35 * v, 'sawtooth', 90, 70); tone(t + 0.1, 0.15, 0.2 * v, 'sawtooth', 110, 80); break;
    case 'xp': tone(t, 0.12, 0.18 * v, 'sine', (1100 + Math.random() * 900) * r, 1800); break;
    case 'levelup': tone(t, 0.14, 0.3 * v, 'sine', 660); tone(t + 0.13, 0.14, 0.3 * v, 'sine', 880); tone(t + 0.26, 0.3, 0.3 * v, 'sine', 1320); break;
    case 'achieve': tone(t, 0.18, 0.32 * v, 'sine', 660); tone(t + 0.16, 0.5, 0.32 * v, 'sine', 990); tone(t + 0.16, 0.5, 0.12 * v, 'triangle', 1320); break;
    case 'splash': noise(t, 0.3, 0.4 * v, 'lowpass', 900, 0.8, 200); break;
    case 'swim': noise(t, 0.18, 0.15 * v, 'lowpass', 600 * r, 1, 300); break;
    case 'door': tone(t, 0.1, 0.25 * v, 'square', 150 * r, 120); noise(t, 0.08, 0.12 * v, 'bandpass', 400, 2); break;
    case 'chest': noise(t, 0.12, 0.22 * v, 'bandpass', 350 * r, 2); tone(t, 0.1, 0.12 * v, 'triangle', 180); break;
    case 'fuse': noise(t, 1.4, 0.25 * v, 'highpass', 2500, 0.5, 5000); break;
    case 'explode': noise(t, 0.9, 0.9 * v, 'lowpass', 400, 0.5, 60); tone(t, 0.5, 0.4 * v, 'sine', 90, 30); break;
    case 'zombie': { var o = tone(t, 0.45, 0.3 * v, 'sawtooth', 120 * r, 90); var lfo = SND.ctx.createOscillator(); var lg = SND.ctx.createGain(); lfo.frequency.value = 7; lg.gain.value = 22; lfo.connect(lg); lg.connect(o.frequency); lfo.start(t); lfo.stop(t + 0.45); break; }
    case 'skeleton': for (var k = 0; k < 4; k++) noise(t + k * 0.07, 0.04, 0.22 * v, 'bandpass', 1400 + Math.random() * 500, 3); break;
    case 'spider': noise(t, 0.2, 0.2 * v, 'bandpass', 900 * r, 4); break;
    case 'cow': { var o2 = tone(t, 0.55, 0.32 * v, 'sawtooth', 170 * r, 115); var l2 = SND.ctx.createOscillator(); var g2 = SND.ctx.createGain(); l2.frequency.value = 5.5; g2.gain.value = 14; l2.connect(g2); g2.connect(o2.frequency); l2.start(t); l2.stop(t + 0.55); break; }
    case 'pig': tone(t, 0.1, 0.3 * v, 'square', 310 * r, 380); tone(t + 0.12, 0.1, 0.28 * v, 'square', 330 * r, 250); break;
    case 'sheep': { var o3 = tone(t, 0.4, 0.28 * v, 'sawtooth', 480 * r, 420); var l3 = SND.ctx.createOscillator(); var g3 = SND.ctx.createGain(); l3.frequency.value = 11; g3.gain.value = 40; l3.connect(g3); g3.connect(o3.frequency); l3.start(t); l3.stop(t + 0.4); break; }
    case 'chicken': tone(t, 0.08, 0.25 * v, 'square', 880 * r, 620); tone(t + 0.1, 0.08, 0.2 * v, 'square', 820 * r, 580); break;
    case 'ocelot': tone(t, 0.28, 0.28 * v, 'sine', 720 * r, 480); tone(t + 0.05, 0.2, 0.15 * v, 'sine', 900 * r, 600); break;
    case 'purr': for (var p = 0; p < 6; p++) noise(t + p * 0.09, 0.05, 0.1 * v, 'lowpass', 180); break;
    case 'bow': noise(t, 0.12, 0.25 * v, 'bandpass', 600, 2); tone(t, 0.1, 0.18 * v, 'sine', 300 * r, 150); break;
    case 'arrow_hit': tone(t, 0.07, 0.3 * v, 'sine', 200 * r, 120); noise(t, 0.05, 0.15 * v, 'lowpass', 800); break;
    case 'firework': tone(t, 0.5, 0.2 * v, 'sine', 300, 1000); noise(t + 0.55, 0.4, 0.4 * v, 'lowpass', 1500, 0.5, 200); break;
    case 'thunder': noise(t, 1.6, 0.5 * v, 'lowpass', 300, 0.5, 50); break;
    case 'fish_bite': noise(t, 0.15, 0.4 * v, 'lowpass', 900, 0.8, 200); tone(t, 0.12, 0.2 * v, 'sine', 500, 300); break;
    case 'cast': noise(t, 0.08, 0.2 * v, 'lowpass', 1200); break;
  }
};

// ---------- generative ambient music ----------
// Soft slow pads + sparse pentatonic melody. Original composition,
// procedurally varied each loop.
var CHORDS = [
  [220.00, 261.63, 329.63],  // Am
  [174.61, 220.00, 261.63],  // F
  [196.00, 246.94, 293.66],  // G
  [261.63, 329.63, 392.00]   // C
];
var PENTA = [523.25, 587.33, 659.25, 783.99, 880.00, 1046.50];

SND.startMusic = function (mode) {
  SND.musicMode = mode || 'menu';
  if (!SND.ctx) return;
  if (SND.musicOn) return; // mode updated above
  SND.musicOn = true;
  SND._step = 0;
  SND._nextTime = now() + 0.5;
  SND.musicTimer = setInterval(SND._musicTick, 400);
};

SND.stopMusic = function () {
  SND.musicOn = false;
  if (SND.musicTimer) { clearInterval(SND.musicTimer); SND.musicTimer = null; }
};

SND._musicTick = function () {
  if (!SND.ctx || !SND.musicOn) return;
  var t = SND._nextTime;
  if (t < now() + 0.1) t = now() + 0.1;
  var c = SND.ctx;
  // pad chord
  var chord = CHORDS[(Math.random() * CHORDS.length) | 0];
  for (var i = 0; i < chord.length; i++) {
    var o = c.createOscillator();
    o.type = 'sine';
    o.frequency.value = chord[i] * (Math.random() < 0.15 ? 0.5 : 1);
    var o2 = c.createOscillator();
    o2.type = 'triangle';
    o2.frequency.value = o.frequency.value * 1.003;
    var g = c.createGain();
    var dur = SND.musicMode === 'game' ? 9 : 12;
    g.gain.setValueAtTime(0.0001, t);
    g.gain.linearRampToValueAtTime(0.045, t + dur * 0.4);
    g.gain.linearRampToValueAtTime(0.0001, t + dur);
    o.connect(g); o2.connect(g);
    var f = c.createBiquadFilter();
    f.type = 'lowpass'; f.frequency.value = 1200;
    g.connect(f); f.connect(SND.mus);
    o.start(t); o.stop(t + dur + 0.1);
    o2.start(t); o2.stop(t + dur + 0.1);
  }
  // sparse melody notes
  var notes = 1 + ((Math.random() * 3) | 0);
  for (var n = 0; n < notes; n++) {
    var nt = t + Math.random() * 6;
    var freq = PENTA[(Math.random() * PENTA.length) | 0];
    var mo = c.createOscillator();
    mo.type = 'sine';
    mo.frequency.value = freq;
    var mg = c.createGain();
    mg.gain.setValueAtTime(0.0001, nt);
    mg.gain.linearRampToValueAtTime(0.055, nt + 0.04);
    mg.gain.exponentialRampToValueAtTime(0.0001, nt + 2.2);
    mo.connect(mg);
    mg.connect(SND.mus);
    if (SND.echoIn) mg.connect(SND.echoIn); // shared echo bus
    mo.start(nt); mo.stop(nt + 2.4);
    (function (osc, gn) { // capture THIS note (var is function-scoped)
      osc.onended = function () { try { osc.disconnect(); gn.disconnect(); } catch (e) {} };
    })(mo, mg);
  }
  SND._nextTime = t + (SND.musicMode === 'game' ? 7 : 9) + Math.random() * 3;
};

window.SND = SND;

</script>
<script>
// ============================================================
// blocks.js — block registry: textures, shapes, hardness, drops
// ============================================================
'use strict';

var B = {};
var BD = []; // defs by id

function defBlock(key, name, o) {
  o = o || {};
  var id = BD.length;
  B[key] = id;
  o.id = id;
  o.key = key;
  o.name = name;
  o.solid = o.solid !== false;
  o.opaque = o.opaque !== false && o.solid && !o.cutout && !o.cross && !o.liquid && !o.special;
  o.hard = o.hard === undefined ? 1 : o.hard;
  o.light = o.light || 0;
  o.sound = o.sound || 'stone';
  o.replaceable = !!o.replaceable;
  o.gravity = !!o.gravity;
  BD.push(o);
  return id;
}

// ---- terrain ----
defBlock('AIR', 'Air', { solid: false, replaceable: true, hard: 0 });
defBlock('STONE', 'Stone', { tex: { all: 'stone' }, hard: 7.5, tool: 'pickaxe', needsTool: 2, drops: function () { return [{ id: 'COBBLE', n: 1 }]; } });
defBlock('GRASS', 'Grass Block', { tex: { top: 'grass_top_plains', bot: 'dirt', side: 'grass_side_plains' }, hard: 2.5, tool: 'shovel', sound: 'grass', drops: function () { return [{ id: 'DIRT', n: 1 }]; } });
defBlock('DIRT', 'Dirt', { tex: { all: 'dirt' }, hard: 2.5, tool: 'shovel', sound: 'dirt' });
defBlock('COBBLE', 'Cobblestone', { tex: { all: 'cobble' }, hard: 10, tool: 'pickaxe', needsTool: 2 });
defBlock('PLANKS', 'Oak Planks', { tex: { all: 'planks' }, hard: 5, tool: 'axe', sound: 'wood' });
defBlock('SAPLING', 'Oak Sapling', { tex: { all: 'sapling' }, solid: false, cross: true, cutout: true, hard: 0.1, sound: 'grass', replaceable: false });
defBlock('BEDROCK', 'Bedrock', { tex: { all: 'bedrock' }, hard: -1 });
defBlock('WATER', 'Water', { tex: { all: 'water' }, solid: false, liquid: 1, replaceable: true, hard: -1 });
defBlock('LAVA', 'Lava', { tex: { all: 'lava' }, solid: false, liquid: 2, replaceable: true, hard: -1, light: 15 });
defBlock('SAND', 'Sand', { tex: { all: 'sand' }, hard: 2.5, tool: 'shovel', sound: 'sand', gravity: true });
defBlock('GRAVEL', 'Gravel', { tex: { all: 'gravel' }, hard: 3, tool: 'shovel', sound: 'dirt', gravity: true });
defBlock('GOLD_ORE', 'Gold Ore', { tex: { all: 'gold_ore' }, hard: 15, tool: 'pickaxe', needsTool: 3 });
defBlock('IRON_ORE', 'Iron Ore', { tex: { all: 'iron_ore' }, hard: 15, tool: 'pickaxe', needsTool: 2 });
defBlock('COAL_ORE', 'Coal Ore', { tex: { all: 'coal_ore' }, hard: 15, tool: 'pickaxe', needsTool: 1, drops: function () { return [{ id: 'coal', n: 1 }]; } });
defBlock('REDSTONE_ORE', 'Redstone Ore', { tex: { all: 'redstone_ore' }, hard: 15, tool: 'pickaxe', needsTool: 3, drops: function () { return [{ id: 'redstone_dust', n: 4 }]; }, light: 0 });
defBlock('DIAMOND_ORE', 'Diamond Ore', { tex: { all: 'diamond_ore' }, hard: 15, tool: 'pickaxe', needsTool: 3, drops: function () { return [{ id: 'diamond', n: 1 }]; } });
defBlock('LOG', 'Oak Log', { tex: { top: 'log_oak_top', bot: 'log_oak_top', side: 'log_oak' }, hard: 10, tool: 'axe', sound: 'wood', log: 'oak' });
defBlock('LEAVES', 'Oak Leaves', { tex: { all: 'leaves_oak' }, cutout: true, hard: 0.8, sound: 'grass', drops: function (rnd) { var d = []; if (rnd() < 0.06) d.push({ id: 'SAPLING', n: 1 }); if (rnd() < 0.05) d.push({ id: 'apple', n: 1 }); return d; } });
defBlock('LOG_BIRCH', 'Birch Log', { tex: { top: 'log_birch_top', bot: 'log_birch_top', side: 'log_birch' }, hard: 10, tool: 'axe', sound: 'wood', log: 'birch' });
defBlock('LEAVES_BIRCH', 'Birch Leaves', { tex: { all: 'leaves_birch' }, cutout: true, hard: 0.8, sound: 'grass', drops: function (rnd) { return rnd() < 0.06 ? [{ id: 'SAPLING', n: 1 }] : []; } });
defBlock('LOG_SPRUCE', 'Spruce Log', { tex: { top: 'log_spruce_top', bot: 'log_spruce_top', side: 'log_spruce' }, hard: 10, tool: 'axe', sound: 'wood', log: 'spruce' });
defBlock('LEAVES_SPRUCE', 'Spruce Leaves', { tex: { all: 'leaves_spruce' }, cutout: true, hard: 0.8, sound: 'grass', drops: function (rnd) { return rnd() < 0.06 ? [{ id: 'SAPLING', n: 1 }] : []; } });
defBlock('LOG_JUNGLE', 'Jungle Log', { tex: { top: 'log_jungle_top', bot: 'log_jungle_top', side: 'log_jungle' }, hard: 10, tool: 'axe', sound: 'wood', log: 'jungle' });
defBlock('LEAVES_JUNGLE', 'Jungle Leaves', { tex: { all: 'leaves_jungle' }, cutout: true, hard: 0.8, sound: 'grass', drops: function (rnd) { return rnd() < 0.06 ? [{ id: 'SAPLING', n: 1 }] : []; } });
defBlock('GLASS', 'Glass', { tex: { all: 'glass' }, cutout: true, hard: 1.5, sound: 'glass', drops: function () { return []; } });
defBlock('WOOL_WHITE', 'Wool', { tex: { all: 'wool_white' }, hard: 2.5, sound: 'grass' });
defBlock('WOOL_RED', 'Red Wool', { tex: { all: 'wool_red' }, hard: 2.5, sound: 'grass' });
defBlock('WOOL_YELLOW', 'Yellow Wool', { tex: { all: 'wool_yellow' }, hard: 2.5, sound: 'grass' });
defBlock('WOOL_GREEN', 'Green Wool', { tex: { all: 'wool_green' }, hard: 2.5, sound: 'grass' });
defBlock('WOOL_BLUE', 'Blue Wool', { tex: { all: 'wool_blue' }, hard: 2.5, sound: 'grass' });
defBlock('WOOL_BLACK', 'Black Wool', { tex: { all: 'wool_black' }, hard: 2.5, sound: 'grass' });
defBlock('WOOL_BROWN', 'Brown Wool', { tex: { all: 'wool_brown' }, hard: 2.5, sound: 'grass' });

// ---- plants ----
defBlock('DANDELION', 'Dandelion', { tex: { all: 'dandelion' }, solid: false, cross: true, cutout: true, hard: 0.05, sound: 'grass' });
defBlock('POPPY', 'Poppy', { tex: { all: 'poppy' }, solid: false, cross: true, cutout: true, hard: 0.05, sound: 'grass' });
defBlock('MUSHROOM_B', 'Brown Mushroom', { tex: { all: 'mushroom_brown' }, solid: false, cross: true, cutout: true, hard: 0.05, sound: 'grass' });
defBlock('MUSHROOM_R', 'Red Mushroom', { tex: { all: 'mushroom_red' }, solid: false, cross: true, cutout: true, hard: 0.05, sound: 'grass' });
defBlock('TALLGRASS', 'Tall Grass', { tex: { all: 'tallgrass' }, solid: false, cross: true, cutout: true, hard: 0.05, sound: 'grass', replaceable: true, drops: function (rnd) { return rnd() < 0.3 ? [{ id: 'seeds', n: 1 }] : []; } });
defBlock('SUGARCANE', 'Sugar Cane', { tex: { all: 'sugarcane' }, solid: false, cross: true, cutout: true, hard: 0.05, sound: 'grass' });
defBlock('CACTUS', 'Cactus', { tex: { top: 'cactus_top', bot: 'cactus_top', side: 'cactus_side' }, hard: 2, sound: 'wood', boxes: [[1, 0, 1, 15, 16, 15]] });

// ---- utility ----
defBlock('CRAFTING', 'Crafting Table', { tex: { top: 'crafting_top', bot: 'planks', side: 'crafting_side', front: 'crafting_side' }, hard: 7.5, tool: 'axe', sound: 'wood' });
defBlock('FURNACE', 'Furnace', { tex: { top: 'furnace_side', bot: 'furnace_side', side: 'furnace_side', front: 'furnace_front' }, hard: 17.5, tool: 'pickaxe', needsTool: 1, container: 'furnace', facing: true });
defBlock('FURNACE_LIT', 'Furnace', { tex: { top: 'furnace_side', bot: 'furnace_side', side: 'furnace_side', front: 'furnace_lit' }, hard: 17.5, tool: 'pickaxe', needsTool: 1, container: 'furnace', facing: true, light: 13, drops: function () { return [{ id: 'FURNACE', n: 1 }]; } });
defBlock('CHEST', 'Chest', { tex: { top: 'chest_top', bot: 'chest_top', side: 'chest_side', front: 'chest_front' }, hard: 7.5, tool: 'axe', sound: 'wood', container: 'chest', facing: true, boxes: [[1, 0, 1, 15, 14, 15]] });
defBlock('TORCH', 'Torch', { tex: { all: 'torch' }, solid: false, special: 'torch', cutout: true, hard: 0.05, light: 14, sound: 'wood' });
defBlock('LADDER', 'Ladder', { tex: { all: 'ladder' }, solid: false, special: 'ladder', cutout: true, hard: 1.2, tool: 'axe', sound: 'wood', climbable: true });
defBlock('FENCE', 'Oak Fence', { tex: { all: 'planks' }, special: 'fence', cutout: false, hard: 7.5, tool: 'axe', sound: 'wood' });
defBlock('DOOR_L', 'Oak Door', { tex: { all: 'door_lower' }, special: 'door', cutout: true, hard: 7.5, tool: 'axe', sound: 'wood', solid: false });
defBlock('DOOR_U', 'Oak Door', { tex: { all: 'door_upper' }, special: 'door', cutout: true, hard: 7.5, tool: 'axe', sound: 'wood', solid: false, drops: function () { return [{ id: 'door_item', n: 1 }]; }, noDrop: true });
defBlock('BED_FOOT', 'Bed', { tex: { top: 'bed_top_foot', bot: 'planks', side: 'bed_side' }, special: 'bed', hard: 2.5, sound: 'wood', noDrop: true, drops: function () { return [{ id: 'bed_item', n: 1 }]; } });
defBlock('BED_HEAD', 'Bed', { tex: { top: 'bed_top_head', bot: 'planks', side: 'bed_side' }, special: 'bed', hard: 2.5, sound: 'wood', noDrop: true, drops: function () { return [{ id: 'bed_item', n: 1 }]; } });
defBlock('SIGN', 'Sign', { tex: { all: 'planks' }, solid: false, special: 'sign', cutout: true, hard: 2.5, tool: 'axe', sound: 'wood', drops: function () { return [{ id: 'sign_item', n: 1 }]; } });
defBlock('FARMLAND', 'Farmland', { tex: { top: 'farmland_dry', bot: 'dirt', side: 'dirt' }, hard: 2.5, tool: 'shovel', sound: 'dirt', boxes: [[0, 0, 0, 16, 15, 16]], drops: function () { return [{ id: 'DIRT', n: 1 }]; } });
defBlock('WHEAT', 'Wheat Crops', { tex: { all: 'wheat_0' }, solid: false, special: 'crop', cutout: true, hard: 0.05, sound: 'grass', drops: function (rnd, meta) { var st = meta ? meta.stage : 0; if (st >= 3) return [{ id: 'wheat', n: 1 }, { id: 'seeds', n: 1 + ((rnd() * 2) | 0) }]; return [{ id: 'seeds', n: 1 }]; } });
defBlock('CAKE', 'Cake', { tex: { top: 'cake_top', bot: 'cake_side', side: 'cake_side' }, special: 'cake', hard: 1.2, sound: 'grass', noDrop: true, drops: function () { return []; } });
defBlock('TNT', 'TNT', { tex: { top: 'tnt_top', bot: 'tnt_top', side: 'tnt_side' }, hard: 0.1, sound: 'grass' });
defBlock('FIRE', 'Fire', { tex: { all: 'fire_0' }, solid: false, special: 'fire', cutout: true, hard: 0.05, light: 15, replaceable: true, drops: function () { return []; } });
defBlock('BOOKSHELF', 'Bookshelf', { tex: { top: 'planks', bot: 'planks', side: 'bookshelf' }, hard: 7.5, tool: 'axe', sound: 'wood', drops: function () { return [{ id: 'book', n: 3 }]; } });
defBlock('MOSSY', 'Moss Stone', { tex: { all: 'mossy' }, hard: 10, tool: 'pickaxe', needsTool: 2 });
defBlock('OBSIDIAN', 'Obsidian', { tex: { all: 'obsidian' }, hard: 50, tool: 'pickaxe', needsTool: 4 });
defBlock('STONEBRICK', 'Stone Bricks', { tex: { all: 'stonebrick' }, hard: 7.5, tool: 'pickaxe', needsTool: 2 });
defBlock('BRICKS', 'Bricks', { tex: { all: 'bricks' }, hard: 7.5, tool: 'pickaxe', needsTool: 2 });
defBlock('SANDSTONE', 'Sandstone', { tex: { top: 'sandstone_top', bot: 'sandstone_top', side: 'sandstone_side' }, hard: 4, tool: 'pickaxe', needsTool: 1 });
defBlock('CLAY', 'Clay', { tex: { all: 'clay' }, hard: 3, tool: 'shovel', sound: 'dirt', drops: function () { return [{ id: 'clay_ball', n: 4 }]; } });
defBlock('GLOWSTONE', 'Glowstone', { tex: { all: 'glowstone' }, hard: 1.5, light: 15, sound: 'glass' });
defBlock('QUARTZ', 'Quartz Block', { tex: { all: 'quartz' }, hard: 4, tool: 'pickaxe', needsTool: 1 });

// ---- slabs & stairs ----
defBlock('SLAB_PLANK', 'Oak Slab', { tex: { all: 'planks' }, hard: 5, tool: 'axe', sound: 'wood', boxes: [[0, 0, 0, 16, 8, 16]], slab: true });
defBlock('SLAB_COBBLE', 'Cobblestone Slab', { tex: { all: 'cobble' }, hard: 10, tool: 'pickaxe', needsTool: 2, boxes: [[0, 0, 0, 16, 8, 16]], slab: true });
defBlock('SLAB_STONE', 'Stone Slab', { tex: { all: 'stone' }, hard: 7.5, tool: 'pickaxe', needsTool: 2, boxes: [[0, 0, 0, 16, 8, 16]], slab: true });
defBlock('STAIR_PLANK', 'Oak Stairs', { tex: { all: 'planks' }, special: 'stairs', hard: 5, tool: 'axe', sound: 'wood' });
defBlock('STAIR_COBBLE', 'Cobblestone Stairs', { tex: { all: 'cobble' }, special: 'stairs', hard: 10, tool: 'pickaxe', needsTool: 2 });

// ---- redstone-ish ----
defBlock('RS_TORCH', 'Redstone Torch', { tex: { all: 'rs_torch' }, solid: false, special: 'torch', cutout: true, hard: 0.05, light: 7, sound: 'wood' });
defBlock('LEVER', 'Lever', { tex: { all: 'planks' }, solid: false, special: 'lever', cutout: true, hard: 1.2, sound: 'wood' });
defBlock('PLATE', 'Pressure Plate', { tex: { all: 'planks' }, solid: false, special: 'plate', cutout: true, hard: 1.2, sound: 'wood' });
defBlock('RS_LAMP', 'Redstone Lamp', { tex: { all: 'glowstone' }, hard: 1, light: 0, sound: 'glass' });

// ---- helpers ----
function bd(idOrKey) {
  if (typeof idOrKey === 'number') return BD[idOrKey];
  return BD[B[idOrKey]];
}
window.B = B;
window.BD = BD;
window.bd = bd;

// does this block id block light / cull faces?
window.opaqueAt = function (id) { return BD[id] && BD[id].opaque; };
window.solidAt = function (id) { return BD[id] && BD[id].solid; };

</script>
<script>
// ============================================================
// items.js — item registry, tools/armor/food, LCE recipe book
// ============================================================
'use strict';

var IT = {};   // key -> item id (>=256)
var ID = [];   // item defs

function defItem(key, name, o) {
  o = o || {};
  var id = 256 + ID.length;
  IT[key] = id;
  o.id = id; o.key = key; o.name = name;
  o.stack = o.stack || 64;
  ID.push(o);
  return id;
}

// unified lookup: block ids < 256, item ids >= 256
function iid(key) {
  if (typeof key === 'number') return key;
  if (B[key] !== undefined) return B[key];
  if (IT[key] !== undefined) return IT[key];
  return -1;
}
function idef(id) {
  if (id >= 256) return ID[id - 256];
  return BD[id] || BD[0];
}

window.IT = IT; window.ID = ID; window.iid = iid; window.idef = idef;

// ---------- materials ----------
defItem('stick', 'Stick', { sprite: 'stick' });
defItem('coal', 'Coal', { sprite: 'coal' });
defItem('charcoal', 'Charcoal', { sprite: 'coal' });
defItem('iron_ingot', 'Iron Ingot', { sprite: 'iron_ingot' });
defItem('gold_ingot', 'Gold Ingot', { sprite: 'gold_ingot' });
defItem('diamond', 'Diamond', { sprite: 'diamond' });
defItem('flint', 'Flint', { sprite: 'flint' });
defItem('string', 'String', { sprite: 'string' });
defItem('feather', 'Feather', { sprite: 'feather' });
defItem('leather', 'Leather', { sprite: 'leather' });
defItem('brick_mat', 'Brick', { sprite: 'brick_item' });
defItem('clay_ball', 'Clay', { sprite: 'clay_ball' });
defItem('bone', 'Bone', { sprite: 'bone' });
defItem('bonemeal', 'Bone Meal', { sprite: 'bonemeal' });
defItem('gunpowder', 'Gunpowder', { sprite: 'gunpowder' });
defItem('redstone_dust', 'Redstone Dust', { sprite: 'p_xp' });
defItem('rotten_flesh', 'Rotten Flesh', { sprite: 'rotten_flesh', food: 4 });
defItem('dye_red', 'Rose Red', { sprite: 'dye_red' });
defItem('dye_yellow', 'Dandelion Yellow', { sprite: 'dye_yellow' });
defItem('dye_green', 'Cactus Green', { sprite: 'dye_green' });
defItem('paper', 'Paper', { sprite: 'paper' });
defItem('book', 'Book', { sprite: 'book' });
defItem('slimeball', 'Slimeball', { sprite: 'p_xp' });

// ---------- food ----------
defItem('apple', 'Apple', { sprite: 'apple', food: 4 });
defItem('golden_apple', 'Golden Apple', { sprite: 'golden_apple', food: 4 });
defItem('bread', 'Bread', { sprite: 'bread', food: 5 });
defItem('egg', 'Egg', { sprite: 'egg' });
defItem('sugar', 'Sugar', { sprite: 'sugar' });
defItem('wheat', 'Wheat', { sprite: 'wheat_item' });
defItem('seeds', 'Seeds', { sprite: 'seeds' });
defItem('porkchop_raw', 'Raw Porkchop', { sprite: 'porkchop_raw', food: 3 });
defItem('porkchop_cooked', 'Cooked Porkchop', { sprite: 'porkchop_cooked', food: 8 });
defItem('beef_raw', 'Raw Beef', { sprite: 'beef_raw', food: 3 });
defItem('beef_cooked', 'Steak', { sprite: 'beef_cooked', food: 8 });
defItem('chicken_raw', 'Raw Chicken', { sprite: 'chicken_raw', food: 2 });
defItem('chicken_cooked', 'Cooked Chicken', { sprite: 'chicken_cooked', food: 6 });
defItem('fish_raw', 'Raw Fish', { sprite: 'fish_raw', food: 2 });
defItem('fish_cooked', 'Cooked Fish', { sprite: 'fish_cooked', food: 5 });

// ---------- tools ----------
var MATS = [
  ['wood', 'Wooden', 1, 2, 59],
  ['stone', 'Stone', 2, 4, 131],
  ['iron', 'Iron', 3, 6, 250],
  ['gold', 'Golden', 1, 12, 32],
  ['diamond', 'Diamond', 4, 8, 1561]
];
var TOOL_TYPES = [
  ['pickaxe', 'Pickaxe', 'pickaxe', 2],
  ['axe', 'Axe', 'axe', 3],
  ['shovel', 'Shovel', 'shovel', 2],
  ['sword', 'Sword', 'sword', 4],
  ['hoe', 'Hoe', 'hoe', 1]
];
for (var mi = 0; mi < MATS.length; mi++) {
  var m = MATS[mi];
  for (var ti = 0; ti < TOOL_TYPES.length; ti++) {
    var t = TOOL_TYPES[ti];
    var dmg = t[3] + (m[0] === 'gold' ? 0 : m[2] >= 4 ? 3 : m[2] - 1);
    if (t[0] === 'sword') dmg = m[2] >= 4 ? 7 : (m[2] + 3);
    if (m[0] === 'gold' && t[0] === 'sword') dmg = 4;
    defItem(t[0] + '_' + m[0], m[1] + ' ' + t[1], {
      sprite: t[0] + '_' + m[0], stack: 1, tool: t[2], tier: m[2],
      speed: m[3], dmg: dmg, dur: m[4]
    });
  }
}
defItem('bow', 'Bow', { sprite: 'bow', stack: 1, dur: 385 });
defItem('arrow', 'Arrow', { sprite: 'arrow' });
defItem('fishing_rod', 'Fishing Rod', { sprite: 'fishing_rod', stack: 1, dur: 65 });
defItem('flintsteel', 'Flint and Steel', { sprite: 'flintsteel', stack: 1, dur: 65 });
defItem('shears', 'Shears', { sprite: 'shears', stack: 1, dur: 238 });
defItem('bucket', 'Bucket', { sprite: 'bucket', stack: 1 });
defItem('water_bucket', 'Water Bucket', { sprite: 'bucket', stack: 1 });
defItem('lava_bucket', 'Lava Bucket', { sprite: 'bucket', stack: 1 });
defItem('milk_bucket', 'Milk Bucket', { sprite: 'milk_bucket', stack: 1 });

// ---------- armor ----------
var AMATS = [
  ['leather', 'Leather', 1, 55],
  ['iron', 'Iron', 2, 240],
  ['gold', 'Golden', 2, 110],
  ['diamond', 'Diamond', 3, 528]
];
var APIECES = [
  ['helmet', 'Helmet', 0, 1],
  ['chestplate', 'Chestplate', 1, 3],
  ['leggings', 'Leggings', 2, 2],
  ['boots', 'Boots', 3, 1]
];
for (var ai = 0; ai < AMATS.length; ai++) {
  for (var pi = 0; pi < APIECES.length; pi++) {
    var am = AMATS[ai], ap = APIECES[pi];
    var pts = ap[3] * (am[2] === 3 ? 2 : am[2]); // diamond double-ish
    defItem(ap[0] + '_' + am[0], am[1] + ' ' + ap[1], {
      sprite: ap[0] + '_' + am[0], stack: 1, armor: pts, dur: am[3], aslot: ap[2]
    });
  }
}

// ---------- placeable block items ----------
defItem('door_item', 'Oak Door', { sprite: 'door_item' });
defItem('bed_item', 'Bed', { sprite: 'bed_item' });
defItem('sign_item', 'Sign', { sprite: 'sign_item' });

// ---------- LCE-style flat recipe book ----------
// {out, outN, ing:[[key,n],...], cat, table}
var RECIPES = [];
function R(out, outN, ing, cat, table) {
  RECIPES.push({ out: out, outN: outN, ing: ing, cat: cat, table: !!table });
}
window.RECIPES = RECIPES;

// Structures
R('PLANKS', 4, [['LOG', 1]], 'structures');
R('PLANKS', 4, [['LOG_BIRCH', 1]], 'structures');
R('PLANKS', 4, [['LOG_SPRUCE', 1]], 'structures');
R('PLANKS', 4, [['LOG_JUNGLE', 1]], 'structures');
R('SLAB_PLANK', 6, [['PLANKS', 3]], 'structures', true);
R('SLAB_COBBLE', 6, [['COBBLE', 3]], 'structures', true);
R('SLAB_STONE', 6, [['STONE', 3]], 'structures', true);
R('STAIR_PLANK', 4, [['PLANKS', 6]], 'structures', true);
R('STAIR_COBBLE', 4, [['COBBLE', 6]], 'structures', true);
R('FENCE', 3, [['PLANKS', 4], ['stick', 2]], 'structures', true);
R('LADDER', 3, [['stick', 7]], 'structures', true);
R('door_item', 3, [['PLANKS', 6]], 'structures', true);
R('bed_item', 1, [['WOOL_WHITE', 3], ['PLANKS', 3]], 'structures', true);
R('CHEST', 1, [['PLANKS', 8]], 'structures', true);
R('sign_item', 3, [['PLANKS', 6], ['stick', 1]], 'structures', true);
R('BOOKSHELF', 1, [['PLANKS', 6], ['book', 3]], 'structures', true);
R('STONEBRICK', 4, [['STONE', 4]], 'structures', true);
R('BRICKS', 1, [['brick_mat', 4]], 'structures', true);
R('SANDSTONE', 1, [['SAND', 4]], 'structures', true);
R('GLASS', 0, [], 'structures'); // placeholder removed below
RECIPES.pop();

// Food
R('bread', 1, [['wheat', 3]], 'food', true);
R('CAKE', 1, [['milk_bucket', 3], ['sugar', 2], ['egg', 1], ['wheat', 3]], 'food', true);
R('golden_apple', 1, [['gold_ingot', 8], ['apple', 1]], 'food', true);
R('sugar', 1, [['SUGARCANE', 1]], 'food');
R('bonemeal', 3, [['bone', 1]], 'food');

// Tools
R('CRAFTING', 1, [['PLANKS', 4]], 'tools');
R('FURNACE', 1, [['COBBLE', 8]], 'tools', true);
R('pickaxe_wood', 1, [['PLANKS', 3], ['stick', 2]], 'tools', true);
R('pickaxe_stone', 1, [['COBBLE', 3], ['stick', 2]], 'tools', true);
R('pickaxe_iron', 1, [['iron_ingot', 3], ['stick', 2]], 'tools', true);
R('pickaxe_gold', 1, [['gold_ingot', 3], ['stick', 2]], 'tools', true);
R('pickaxe_diamond', 1, [['diamond', 3], ['stick', 2]], 'tools', true);
R('axe_wood', 1, [['PLANKS', 3], ['stick', 2]], 'tools', true);
R('axe_stone', 1, [['COBBLE', 3], ['stick', 2]], 'tools', true);
R('axe_iron', 1, [['iron_ingot', 3], ['stick', 2]], 'tools', true);
R('axe_gold', 1, [['gold_ingot', 3], ['stick', 2]], 'tools', true);
R('axe_diamond', 1, [['diamond', 3], ['stick', 2]], 'tools', true);
R('shovel_wood', 1, [['PLANKS', 1], ['stick', 2]], 'tools', true);
R('shovel_stone', 1, [['COBBLE', 1], ['stick', 2]], 'tools', true);
R('shovel_iron', 1, [['iron_ingot', 1], ['stick', 2]], 'tools', true);
R('shovel_gold', 1, [['gold_ingot', 1], ['stick', 2]], 'tools', true);
R('shovel_diamond', 1, [['diamond', 1], ['stick', 2]], 'tools', true);
R('hoe_wood', 1, [['PLANKS', 2], ['stick', 2]], 'tools', true);
R('hoe_stone', 1, [['COBBLE', 2], ['stick', 2]], 'tools', true);
R('hoe_iron', 1, [['iron_ingot', 2], ['stick', 2]], 'tools', true);
R('hoe_gold', 1, [['gold_ingot', 2], ['stick', 2]], 'tools', true);
R('hoe_diamond', 1, [['diamond', 2], ['stick', 2]], 'tools', true);
R('fishing_rod', 1, [['stick', 3], ['string', 2]], 'tools', true);
R('flintsteel', 1, [['iron_ingot', 1], ['flint', 1]], 'tools');
R('shears', 1, [['iron_ingot', 2]], 'tools');
R('bucket', 1, [['iron_ingot', 3]], 'tools', true);

// Combat
R('sword_wood', 1, [['PLANKS', 2], ['stick', 1]], 'combat', true);
R('sword_stone', 1, [['COBBLE', 2], ['stick', 1]], 'combat', true);
R('sword_iron', 1, [['iron_ingot', 2], ['stick', 1]], 'combat', true);
R('sword_gold', 1, [['gold_ingot', 2], ['stick', 1]], 'combat', true);
R('sword_diamond', 1, [['diamond', 2], ['stick', 1]], 'combat', true);
R('bow', 1, [['stick', 3], ['string', 3]], 'combat', true);
R('arrow', 4, [['flint', 1], ['stick', 1], ['feather', 1]], 'combat', true);

// Armor
R('helmet_leather', 1, [['leather', 5]], 'armor', true);
R('chestplate_leather', 1, [['leather', 8]], 'armor', true);
R('leggings_leather', 1, [['leather', 7]], 'armor', true);
R('boots_leather', 1, [['leather', 4]], 'armor', true);
R('helmet_iron', 1, [['iron_ingot', 5]], 'armor', true);
R('chestplate_iron', 1, [['iron_ingot', 8]], 'armor', true);
R('leggings_iron', 1, [['iron_ingot', 7]], 'armor', true);
R('boots_iron', 1, [['iron_ingot', 4]], 'armor', true);
R('helmet_gold', 1, [['gold_ingot', 5]], 'armor', true);
R('chestplate_gold', 1, [['gold_ingot', 8]], 'armor', true);
R('leggings_gold', 1, [['gold_ingot', 7]], 'armor', true);
R('boots_gold', 1, [['gold_ingot', 4]], 'armor', true);
R('helmet_diamond', 1, [['diamond', 5]], 'armor', true);
R('chestplate_diamond', 1, [['diamond', 8]], 'armor', true);
R('leggings_diamond', 1, [['diamond', 7]], 'armor', true);
R('boots_diamond', 1, [['diamond', 4]], 'armor', true);

// Redstone
R('RS_TORCH', 1, [['redstone_dust', 1], ['stick', 1]], 'redstone');
R('LEVER', 1, [['stick', 1], ['COBBLE', 1]], 'redstone');
R('PLATE', 1, [['PLANKS', 2]], 'redstone');
R('TNT', 1, [['gunpowder', 5], ['SAND', 4]], 'redstone', true);

// Misc
R('stick', 4, [['PLANKS', 2]], 'misc');
R('TORCH', 4, [['stick', 1], ['coal', 1]], 'misc');
R('TORCH', 4, [['stick', 1], ['charcoal', 1]], 'misc');
R('paper', 3, [['SUGARCANE', 3]], 'misc');
R('book', 1, [['paper', 3], ['leather', 1]], 'misc');
R('WOOL_WHITE', 1, [['string', 4]], 'misc');
R('dye_red', 2, [['POPPY', 1]], 'misc');
R('dye_yellow', 2, [['DANDELION', 1]], 'misc');
R('dye_green', 1, [['CACTUS', 1]], 'misc');

// Decoration
R('WOOL_RED', 1, [['WOOL_WHITE', 1], ['dye_red', 1]], 'deco');
R('WOOL_YELLOW', 1, [['WOOL_WHITE', 1], ['dye_yellow', 1]], 'deco');
R('WOOL_GREEN', 1, [['WOOL_WHITE', 1], ['dye_green', 1]], 'deco');
R('GLOWSTONE', 1, [['redstone_dust', 4], ['gold_ingot', 4]], 'deco', true);

// ---------- furnace ----------
var SMELT = {
  'IRON_ORE': 'iron_ingot',
  'GOLD_ORE': 'gold_ingot',
  'SAND': 'GLASS',
  'COBBLE': 'STONE',
  'LOG': 'charcoal',
  'LOG_BIRCH': 'charcoal',
  'LOG_SPRUCE': 'charcoal',
  'LOG_JUNGLE': 'charcoal',
  'clay_ball': 'brick_mat',
  'porkchop_raw': 'porkchop_cooked',
  'beef_raw': 'beef_cooked',
  'chicken_raw': 'chicken_cooked',
  'fish_raw': 'fish_cooked'
};
var FUEL = {
  'coal': 80, 'charcoal': 80,
  'PLANKS': 15, 'LOG': 15, 'LOG_BIRCH': 15, 'LOG_SPRUCE': 15, 'LOG_JUNGLE': 15,
  'stick': 5, 'SAPLING': 5, 'CRAFTING': 15, 'CHEST': 15,
  'pickaxe_wood': 10, 'axe_wood': 10, 'shovel_wood': 10, 'sword_wood': 10, 'hoe_wood': 10
};
window.SMELT = SMELT; window.FUEL = FUEL;

// crafting category metadata (order + label + icon item)
var CRAFT_CATS = [
  { key: 'food', label: 'Food', icon: 'bread' },
  { key: 'structures', label: 'Structures', icon: 'PLANKS' },
  { key: 'tools', label: 'Tools', icon: 'pickaxe_iron' },
  { key: 'combat', label: 'Combat', icon: 'sword_iron' },
  { key: 'armor', label: 'Armor', icon: 'chestplate_iron' },
  { key: 'redstone', label: 'Redstone', icon: 'RS_TORCH' },
  { key: 'misc', label: 'Misc', icon: 'stick' },
  { key: 'deco', label: 'Decoration', icon: 'POPPY' }
];
window.CRAFT_CATS = CRAFT_CATS;

</script>
<script>
// ============================================================
// worldgen.js — classic finite-world generation:
// biomes, terrain, caves, ores, trees, structures,
// the original tutorial world layout and Battle arenas.
// All layouts are original designs.
// ============================================================
'use strict';

var WG = {};

WG.BIOME = {
  OCEAN: 0, BEACH: 1, PLAINS: 2, FOREST: 3, DESERT: 4,
  HILLS: 5, TAIGA: 6, SWAMP: 7, JUNGLE: 8
};
WG.BIOME_NAME = ['Ocean', 'Beach', 'Plains', 'Forest', 'Desert', 'Extreme Hills', 'Taiga', 'Swamp', 'Jungle'];

// biome params: [base, detailAmp, ridgeAmp]
var BIOME_H = {
  0: [30, 3, 0], 1: [62, 2.5, 0], 2: [63, 6, 0], 3: [65, 8, 0], 4: [64, 5, 0],
  5: [60, 6, 52], 6: [66, 10, 0], 7: [61, 3, 0], 8: [65, 9, 0]
};

WG.gen = function (world, opts, onProg, onDone) {
  opts = opts || {};
  var seed = world.seed;
  var nE = new Noise(seed ^ 0x1234), nM = new Noise(seed ^ 0x9A11),
    nT = new Noise(seed ^ 0x55F0), nH = new Noise(seed ^ 0xC0DE),
    nD = new Noise(seed ^ 0x7E21), nC1 = new Noise(seed ^ 0x31F1),
    nC2 = new Noise(seed ^ 0x66D2), nCl = new Noise(seed ^ 0x1997);
  var SZ = world.size, H = world.h, SEA = world.sea;
  var hmap = new Int16Array(SZ * SZ);
  var bio = world.biome;
  var rng = mulberry32(seed ^ 0xBEEF);

  // ---------- phase 1: heightmap + biome ----------
  function phase1(col) {
    var x = col % SZ, z = (col / SZ) | 0;
    var e = nE.fbm2(x / 260, z / 260, 4);
    var m = nM.ridge2(x / 150 + 500, z / 150, 4);
    var t = nT.fbm2(x / 340 + 913, z / 340 + 37, 3);
    var hu = nH.fbm2(x / 300 - 77, z / 300 + 511, 3);
    var d = nD.n2(x / 26, z / 26);
    var b;
    if (e < 0.40) b = WG.BIOME.OCEAN;
    else if (e < 0.435) b = WG.BIOME.BEACH;
    else if (m > 0.66 && t > 0.30) b = WG.BIOME.HILLS;
    else if (t < 0.32) b = WG.BIOME.TAIGA;
    else if (t > 0.66 && hu < 0.50) b = WG.BIOME.DESERT;
    else if (t > 0.60 && hu > 0.66) b = WG.BIOME.JUNGLE;
    else if (hu > 0.68) b = WG.BIOME.SWAMP;
    else if (hu > 0.52) b = WG.BIOME.FOREST;
    else b = WG.BIOME.PLAINS;
    var P = BIOME_H[b];
    var h = P[0] + d * P[1] + m * m * P[2];
    // tutorial world: flatten a generous plaza around the middle
    if (opts.tutorial) {
      var dxc = x - SZ / 2, dzc = z - SZ / 2, dist = Math.sqrt(dxc * dxc + dzc * dzc);
      if (dist < 96) {
        var f = dist < 60 ? 1 : 1 - (dist - 60) / 36;
        h = h * (1 - f) + 68 * f;
        if (f > 0.55 && b !== WG.BIOME.OCEAN) b = WG.BIOME.PLAINS;
      }
    }
    if (h < 2) h = 2; if (h > 120) h = 120;
    hmap[col] = h | 0;
    bio[col] = b;
  }

  // ---------- phase 2: terrain fill ----------
  function phase2(col) {
    var x = col % SZ, z = (col / SZ) | 0;
    var h = hmap[col], b = bio[col];
    var base = (x * SZ + z) * H;
    var blocks = world.blocks;
    var underwater = h < SEA;
    // bedrock
    blocks[base] = B.BEDROCK;
    if (nCl.n2(x / 3, z / 3) < 0.5) blocks[base + 1] = B.BEDROCK;
    if (nCl.n2(x / 3 + 50, z / 3 + 50) < 0.3) blocks[base + 2] = B.BEDROCK;
    var topId, fillId, fillN;
    if (b === WG.BIOME.DESERT) { topId = B.SAND; fillId = B.SAND; fillN = 4; }
    else if (b === WG.BIOME.BEACH) { topId = B.SAND; fillId = B.SAND; fillN = 3; }
    else if (underwater) {
      topId = (b === WG.BIOME.SWAMP) ? B.DIRT : (nCl.n2(x / 17, z / 17) < 0.35 ? B.GRAVEL : B.SAND);
      fillId = B.DIRT; fillN = 3;
    } else { topId = B.GRASS; fillId = B.DIRT; fillN = 3; }
    for (var y = 3; y <= h; y++) {
      var id;
      if (y === h) id = topId;
      else if (y > h - 1 - fillN) id = fillId;
      else if (b === WG.BIOME.DESERT && y > h - fillN - 4) id = B.SANDSTONE;
      else if (b === WG.BIOME.HILLS && y > 96) id = B.STONE;
      else id = B.STONE;
      blocks[base + y] = id;
    }
    // water
    for (var w = h + 1; w <= SEA; w++) blocks[base + w] = B.WATER;
  }

  // ---------- phase 3: caves ----------
  // lattice noise caves + worm tunnels
  var LAT = 4, LX = (SZ / LAT) + 1, LY = (H / LAT) + 1;
  var latA = null, latB = null;
  function latIdx(i, j, k) { return (i * LY + j) * LX + k; }
  function buildLattice(li) {
    // li goes over flat lattice cells
    var k = li % LX, j = ((li / LX) | 0) % LY, i = (li / (LX * LY)) | 0;
    var wx = i * LAT, wy = j * LAT, wz = k * LAT;
    latA[li] = nC1.n3(wx / 28, wy / 20, wz / 28);
    latB[li] = nC2.n3(wx / 28, wy / 20, wz / 28);
  }
  function latAt(arr, x, y, z) {
    // trilinear sample of the coarse lattice
    var fx = x / LAT, fy = y / LAT, fz = z / LAT;
    var i = fx | 0, j = fy | 0, k = fz | 0;
    var tx = fx - i, ty = fy - j, tz = fz - k;
    if (i >= LX - 1) { i = LX - 2; tx = 1; }
    if (j >= LY - 1) { j = LY - 2; ty = 1; }
    if (k >= LX - 1) { k = LX - 2; tz = 1; }
    var c000 = arr[latIdx(i, j, k)], c100 = arr[latIdx(i + 1, j, k)],
      c010 = arr[latIdx(i, j + 1, k)], c110 = arr[latIdx(i + 1, j + 1, k)],
      c001 = arr[latIdx(i, j, k + 1)], c101 = arr[latIdx(i + 1, j, k + 1)],
      c011 = arr[latIdx(i, j + 1, k + 1)], c111 = arr[latIdx(i + 1, j + 1, k + 1)];
    var a = c000 + (c100 - c000) * tx, b2 = c010 + (c110 - c010) * tx;
    var c = c001 + (c101 - c001) * tx, d = c011 + (c111 - c011) * tx;
    var e1 = a + (b2 - a) * ty, e2 = c + (d - c) * ty;
    return e1 + (e2 - e1) * tz;
  }
  function phase3col(col) {
    var x = col % SZ, z = (col / SZ) | 0;
    var h = hmap[col], b = bio[col];
    var base = (x * SZ + z) * H;
    var blocks = world.blocks;
    var maxY = h - 3;
    if (b === WG.BIOME.OCEAN) maxY = Math.min(maxY, SEA - 8);
    for (var y = 4; y <= maxY; y++) {
      var id = blocks[base + y];
      if (id !== B.STONE && id !== B.DIRT && id !== B.GRASS && id !== B.SAND && id !== B.GRAVEL) continue;
      var a = latAt(latA, x, y, z), b2 = latAt(latB, x, y, z);
      var th = 0.072;
      if (Math.abs(a - 0.5) < th && Math.abs(b2 - 0.5) < th) {
        blocks[base + y] = (y < 11) ? B.LAVA : B.AIR;
      }
    }
  }
  function carveSphere(cx, cy, cz, r) {
    var blocks = world.blocks;
    var r2 = r * r;
    var x0 = Math.max(1, cx - r | 0), x1 = Math.min(world.size - 2, cx + r + 1 | 0);
    var z0 = Math.max(1, cz - r | 0), z1 = Math.min(world.size - 2, cz + r + 1 | 0);
    var y0 = Math.max(2, cy - r | 0), y1 = Math.min(world.h - 2, cy + r + 1 | 0);
    for (var x = x0; x <= x1; x++) for (var z = z0; z <= z1; z++) {
      var base = (x * world.size + z) * world.h;
      var hh = hmap[x * world.size + z];
      for (var y = y0; y <= y1; y++) {
        var dx = x - cx, dy = y - cy, dz = z - cz;
        if (dx * dx + dy * dy + dz * dz > r2) continue;
        var id = blocks[base + y];
        if (id === B.STONE || id === B.DIRT || id === B.GRASS || id === B.SAND || id === B.GRAVEL || id === B.AIR) {
          if (y >= hh - 2 && y < hh + 1 && rng() < 0.75) continue; // keep a surface crust most of the time
          blocks[base + y] = (y < 11) ? B.LAVA : B.AIR;
        }
      }
    }
  }
  function worm(w) {
    var r2 = mulberry32(seed ^ (0xE000 + w * 7919));
    var x = 40 + r2() * (SZ - 80), z = 40 + r2() * (SZ - 80);
    var col = ((x | 0) * SZ + (z | 0));
    var y = 12 + r2() * Math.max(8, hmap[col] - 24);
    var yaw = r2() * Math.PI * 2, pitch = (r2() - 0.5) * 0.5;
    var len = 90 + (r2() * 100) | 0, r = 1.3 + r2() * 1.4;
    for (var s = 0; s < len; s++) {
      carveSphere(x, y, z, r * (0.8 + 0.4 * Math.sin(s * 0.3)));
      yaw += (r2() - 0.5) * 0.5; pitch += (r2() - 0.5) * 0.24;
      pitch = Math.max(-0.7, Math.min(0.7, pitch));
      x += Math.cos(yaw) * Math.cos(pitch) * 2;
      z += Math.sin(yaw) * Math.cos(pitch) * 2;
      y += Math.sin(pitch) * 2;
      if (x < 30 || x > SZ - 30 || z < 30 || z > SZ - 30 || y < 6) break;
      if (y > 100) y = 100;
      if (s % 40 === 39) r = 1.3 + r2() * 1.4;
    }
  }

  // ---------- phase 4: ores ----------
  var ORES = [
    ['COAL_ORE', 18, 8, 6, 100],
    ['IRON_ORE', 14, 6, 6, 58],
    ['GOLD_ORE', 3, 5, 4, 32],
    ['REDSTONE_ORE', 6, 6, 4, 16],
    ['DIAMOND_ORE', 2, 4, 3, 15],
    ['GRAVEL', 6, 12, 8, 100],
    ['DIRT', 6, 12, 8, 100]
  ];
  function oreVein(chunkI) {
    var cx = chunkI % (SZ >> 4), cz = (chunkI / (SZ >> 4)) | 0;
    var r2 = mulberry32(seed ^ (0x0E5 + chunkI * 31));
    for (var oi = 0; oi < ORES.length; oi++) {
      var ore = ORES[oi];
      var tries = ore[1] * (opts.richOres ? 1.4 : 1) | 0;
      for (var t = 0; t < tries; t++) {
        if (r2() > 0.72) continue; // density
        var sx = cx * 16 + (r2() * 16) | 0, sz = cz * 16 + (r2() * 16) | 0;
        var sy = 4 + (r2() * (ore[4] - 4)) | 0;
        var n = 2 + (r2() * ore[2]) | 0;
        var vx = sx, vy = sy, vz = sz;
        for (var v = 0; v < n; v++) {
          if (vx >= 0 && vx < SZ && vz >= 0 && vz < SZ && vy > 3 && vy < H - 6) {
            var ii = (vx * SZ + vz) * H + vy;
            if (world.blocks[ii] === B.STONE) world.blocks[ii] = B[ore[0]];
          }
          vx += ((r2() * 3) | 0) - 1; vy += ((r2() * 3) | 0) - 1; vz += ((r2() * 3) | 0) - 1;
        }
      }
    }
  }

  // ---------- phase 5: surface features ----------
  function topSolid(x, z) {
    var base = (x * SZ + z) * H;
    for (var y = H - 1; y > 0; y--) {
      var id = world.blocks[base + y];
      if (id !== B.AIR && !BD[id].cross) return y;
    }
    return 0;
  }
  function setF(x, y, z, id, force) {
    if (x < 1 || x >= SZ - 1 || z < 1 || z >= SZ - 1 || y < 1 || y >= H - 1) return;
    var i = (x * SZ + z) * H + y;
    var cur = world.blocks[i];
    if (force || cur === B.AIR || BD[cur].cross || BD[cur].replaceable) world.blocks[i] = id;
  }
  function treeOak(x, y, z, r2) {
    var th = 4 + ((r2() * 3) | 0);
    for (var i = 0; i < th; i++) setF(x, y + i, z, B.LOG, true);
    var top = y + th;
    for (var dy = -2; dy <= 1; dy++) {
      var rr = dy >= 1 ? 1 : (dy === 0 ? 2 : 2);
      for (var dx = -rr; dx <= rr; dx++) for (var dz = -rr; dz <= rr; dz++) {
        if (dx * dx + dz * dz + dy * dy * 2 > rr * rr + rr) continue;
        if (dx === 0 && dz === 0 && dy < 1) continue;
        setF(x + dx, top + dy, z + dz, B.LEAVES);
      }
    }
  }
  function treeBirch(x, y, z, r2) {
    var th = 5 + ((r2() * 2) | 0);
    for (var i = 0; i < th; i++) setF(x, y + i, z, B.LOG_BIRCH, true);
    var top = y + th;
    for (var dy = -2; dy <= 1; dy++) {
      var rr = dy >= 1 ? 1 : 2;
      for (var dx = -rr; dx <= rr; dx++) for (var dz = -rr; dz <= rr; dz++) {
        if (dx * dx + dz * dz > rr * rr + 1) continue;
        if (dx === 0 && dz === 0 && dy < 1) continue;
        setF(x + dx, top + dy, z + dz, B.LEAVES_BIRCH);
      }
    }
  }
  function treeSpruce(x, y, z, r2) {
    var th = 6 + ((r2() * 3) | 0);
    for (var i = 0; i < th; i++) setF(x, y + i, z, B.LOG_SPRUCE, true);
    var top = y + th;
    setF(x, top + 1, z, B.LEAVES_SPRUCE);
    for (var dy = 0; dy >= -th + 3; dy--) {
      var rr = ((-dy) % 3 === 0) ? Math.min(2, 1 + ((-dy / 4) | 0)) : Math.min(1, ((-dy / 4) | 0));
      if (dy > -2) rr = 1;
      for (var dx = -rr; dx <= rr; dx++) for (var dz = -rr; dz <= rr; dz++) {
        if (Math.abs(dx) === rr && Math.abs(dz) === rr && rr > 1) continue;
        if (dx === 0 && dz === 0) continue;
        setF(x + dx, top + dy, z + dz, B.LEAVES_SPRUCE);
      }
    }
  }
  function treeJungle(x, y, z, r2) {
    var th = 7 + ((r2() * 4) | 0);
    for (var i = 0; i < th; i++) setF(x, y + i, z, B.LOG_JUNGLE, true);
    var top = y + th;
    for (var dy = -2; dy <= 2; dy++) {
      var rr = dy === 2 ? 1 : (dy === -2 ? 2 : 3);
      for (var dx = -rr; dx <= rr; dx++) for (var dz = -rr; dz <= rr; dz++) {
        if (dx * dx + dz * dz > rr * rr + 1) continue;
        if (dx === 0 && dz === 0 && dy < 1) continue;
        setF(x + dx, top + dy, z + dz, B.LEAVES_JUNGLE);
      }
    }
  }
  function nearWater(x, z, y) {
    for (var dx = -3; dx <= 3; dx++) for (var dz = -3; dz <= 3; dz++) {
      var xx = x + dx, zz = z + dz;
      if (xx < 0 || zz < 0 || xx >= SZ || zz >= SZ) continue;
      if (world.blocks[(xx * SZ + zz) * H + y] === B.WATER) return true;
    }
    return false;
  }
  function features(chunkI) {
    var cx = chunkI % (SZ >> 4), cz = (chunkI / (SZ >> 4)) | 0;
    var r2 = mulberry32(seed ^ (0xFEA7 + chunkI * 613));
    var bx = cx * 16, bz = cz * 16;
    var bb = bio[(bx + 8) * SZ + (bz + 8)];
    var treeTries = 0, grassTries = 0, flowerTries = 0;
    if (bb === WG.BIOME.FOREST) { treeTries = 9; grassTries = 12; flowerTries = 3; }
    else if (bb === WG.BIOME.JUNGLE) { treeTries = 6; grassTries = 16; flowerTries = 2; }
    else if (bb === WG.BIOME.TAIGA) { treeTries = 8; grassTries = 6; flowerTries = 0; }
    else if (bb === WG.BIOME.PLAINS) { treeTries = 0.5; grassTries = 26; flowerTries = 6; }
    else if (bb === WG.BIOME.SWAMP) { treeTries = 2; grassTries = 10; flowerTries = 1; }
    else if (bb === WG.BIOME.HILLS) { treeTries = 1.5; grassTries = 8; flowerTries = 1; }
    else if (bb === WG.BIOME.DESERT) { treeTries = 0; grassTries = 1; flowerTries = 0; }
    // trees
    var nT = (treeTries * (0.7 + r2() * 0.6)) | 0;
    for (var i = 0; i < nT; i++) {
      var x = bx + (r2() * 16) | 0, z = bz + (r2() * 16) | 0;
      var b2 = bio[x * SZ + z];
      var y = topSolid(x, z);
      var gid = world.blocks[(x * SZ + z) * H + y];
      if (gid !== B.GRASS && gid !== B.DIRT) continue;
      if (b2 === WG.BIOME.TAIGA || (b2 === WG.BIOME.HILLS && r2() < 0.5)) treeSpruce(x, y + 1, z, r2);
      else if (b2 === WG.BIOME.JUNGLE) treeJungle(x, y + 1, z, r2);
      else if (b2 === WG.BIOME.FOREST && r2() < 0.3) treeBirch(x, y + 1, z, r2);
      else if (b2 === WG.BIOME.SWAMP) treeOak(x, y + 1, z, r2);
      else treeOak(x, y + 1, z, r2);
    }
    // grass / flowers / mushrooms
    var nG = (grassTries * (0.6 + r2() * 0.8)) | 0;
    for (var g = 0; g < nG; g++) {
      var x2 = bx + (r2() * 16) | 0, z2 = bz + (r2() * 16) | 0;
      var y2 = topSolid(x2, z2);
      if (world.blocks[(x2 * SZ + z2) * H + y2] === B.GRASS) setF(x2, y2 + 1, z2, B.TALLGRASS);
    }
    var nF = (flowerTries * (0.6 + r2() * 0.8)) | 0;
    for (var f = 0; f < nF; f++) {
      var x3 = bx + (r2() * 16) | 0, z3 = bz + (r2() * 16) | 0;
      var y3 = topSolid(x3, z3);
      if (world.blocks[(x3 * SZ + z3) * H + y3] === B.GRASS) setF(x3, y3 + 1, z3, r2() < 0.5 ? B.DANDELION : B.POPPY);
    }
    var bb = bio[bx * SZ + bz + 8];
    if (bb === WG.BIOME.SWAMP || bb === WG.BIOME.TAIGA) {
      for (var m = 0; m < 2; m++) {
        var x4 = bx + (r2() * 16) | 0, z4 = bz + (r2() * 16) | 0;
        var y4 = topSolid(x4, z4);
        if (world.blocks[(x4 * SZ + z4) * H + y4] === B.GRASS && world.blocks[(x4 * SZ + z4) * H + y4 + 1] === B.AIR)
          setF(x4, y4 + 1, z4, r2() < 0.5 ? B.MUSHROOM_B : B.MUSHROOM_R);
      }
    }
    // cactus
    if (bb === WG.BIOME.DESERT) {
      for (var c = 0; c < 3; c++) {
        var x5 = bx + (r2() * 16) | 0, z5 = bz + (r2() * 16) | 0;
        var y5 = topSolid(x5, z5);
        if (world.blocks[(x5 * SZ + z5) * H + y5] === B.SAND && r2() < 0.5) {
          var ch = 1 + ((r2() * 3) | 0);
          for (var h2 = 0; h2 < ch; h2++) setF(x5, y5 + 1 + h2, z5, B.CACTUS);
        }
      }
    }
    // sugar cane
    for (var s = 0; s < 3; s++) {
      var x6 = bx + (r2() * 16) | 0, z6 = bz + (r2() * 16) | 0;
      var y6 = topSolid(x6, z6);
      var g6 = world.blocks[(x6 * SZ + z6) * H + y6];
      if ((g6 === B.GRASS || g6 === B.SAND) && y6 >= SEA - 1 && y6 <= SEA + 2 && nearWater(x6, z6, SEA)) {
        var ch2 = 1 + ((r2() * 3) | 0);
        for (var h3 = 0; h3 < ch2; h3++) setF(x6, y6 + 1 + h3, z6, B.SUGARCANE);
      }
    }
    // clay patches in shallow water
    for (var p = 0; p < 3; p++) {
      var x7 = bx + (r2() * 16) | 0, z7 = bz + (r2() * 16) | 0;
      var y7 = topSolid(x7, z7);
      if (world.blocks[(x7 * SZ + z7) * H + y7 + 1] === B.WATER && y7 > SEA - 5) {
        for (var dx = -2; dx <= 2; dx++) for (var dz = -2; dz <= 2; dz++) {
          if (r2() < 0.6) setF(x7 + dx, y7, z7 + dz, B.CLAY, true);
        }
      }
    }
    // buried loot rooms
    if (opts.structures && r2() < 0.045) {
      var rx = bx + 4 + ((r2() * 8) | 0), rz = bz + 4 + ((r2() * 8) | 0);
      var ry = 10 + ((r2() * 26) | 0);
      var ok = true;
      for (var dx2 = -3; dx2 <= 3 && ok; dx2++) for (var dz2 = -3; dz2 <= 3 && ok; dz2++) {
        if (world.blocks[((rx + dx2) * SZ + (rz + dz2)) * H + ry] !== B.STONE) ok = false;
      }
      if (ok) {
        for (var dx3 = -3; dx3 <= 3; dx3++) for (var dz3 = -3; dz3 <= 3; dz3++) for (var dy3 = 0; dy3 <= 4; dy3++) {
          var edge = Math.abs(dx3) === 3 || Math.abs(dz3) === 3 || dy3 === 0 || dy3 === 4;
          var id2 = edge ? (r2() < 0.3 ? B.MOSSY : B.COBBLE) : B.AIR;
          setF(rx + dx3, ry + dy3, rz + dz3, id2, true);
        }
        setF(rx, ry + 1, rz, B.CHEST, true);
        world.be[rx + ',' + ry + ',' + rz] = { type: 'chest', loot: 'dungeon', items: [] };
      }
    }
  }

  // ---------- phase 6: finalize ----------
  function finalizeCol(col) {
    var x = col % SZ, z = (col / SZ) | 0;
    world.computeHmap(x, z);
  }

  // ---------- run all phases time-sliced ----------
  var tasks = [];
  function T(n, fn) { tasks.push({ n: n, fn: fn }); }
  var NC = SZ * SZ, NCH = (SZ >> 4) * (SZ >> 4);
  var NLAT = LX * LY * LX;
  T(NC, phase1);
  T(NC, phase2);
  tasks.push({
    n: 1, fn: function () {
      latA = new Float32Array(NLAT); latB = new Float32Array(NLAT);
    }
  });
  T(NLAT, buildLattice);
  T(NC, phase3col);
  T(90, worm);
  T(NCH, oreVein);
  T(NCH, features);
  T(NC, finalizeCol);
  var labels = ['Shaping terrain', 'Filling world', 'Carving caves', 'Digging tunnels', 'Scattering ores', 'Growing forests', 'Finishing up'];
  runTasks(tasks, labels, onProg, function () {
    // spawn point: spiral out from center for dry grass
    world.findSpawn();
    if (opts.tutorial) buildTutorial(world, onDone); else onDone();
  });
};

// task runner: budget-sliced
function runTasks(tasks, labels, onProg, onDone) {
  var ti = 0, si = 0, total = 0, done = 0, li = 0;
  for (var i = 0; i < tasks.length; i++) total += tasks[i].n;
  var last = performance.now();
  function slice() {
    var t0 = performance.now();
    while (ti < tasks.length) {
      var tk = tasks[ti];
      var step = Math.max(1, Math.min(tk.n - si, 4000));
      for (var k = 0; k < step; k++) tk.fn(si + k);
      si += step; done += step;
      if (si >= tk.n) { ti++; si = 0; if (ti < tasks.length && tasks[ti].n > 50) li = Math.min(li + 1, labels.length - 1); }
      if (performance.now() - t0 > 24) break;
    }
    if (onProg) onProg(labels[li] || labels[labels.length - 1], done / total);
    if (ti < tasks.length) { requestAnimationFrame(slice); return; }
    onDone();
  }
  requestAnimationFrame(slice);
}

// ============================================================
// structure kit (shared by tutorial + battle)
// ============================================================
var SK = {};

SK.box = function (w, _pad, x0, y0, z0, x1, y1, z1, id) {
  for (var x = x0; x <= x1; x++) for (var y = y0; y <= y1; y++) for (var z = z0; z <= z1; z++) w.setF(x, y, z, id);
};
SK.walls = function (w, x0, y0, z0, x1, y1, z1, id) {
  for (var x = x0; x <= x1; x++) for (var y = y0; y <= y1; y++) for (var z = z0; z <= z1; z++) {
    if (x === x0 || x === x1 || z === z0 || z === z1) w.setF(x, y, z, id);
  }
};
SK.floor = function (w, x0, y, z0, x1, z1, id) {
  for (var x = x0; x <= x1; x++) for (var z = z0; z <= z1; z++) w.setF(x, y, z, id);
};
// cottage with door gap + torches + window holes
SK.cottage = function (w, x0, y0, z0, wd, dp, opt) {
  opt = opt || {};
  var wall = opt.wall || B.PLANKS, beam = opt.beam || B.LOG, roofI = opt.roof || B.WOOL_RED;
  var x1 = x0 + wd - 1, z1 = z0 + dp - 1, h = opt.h || 4;
  // floor
  SK.floor(w, x0, y0 - 1, z0, x1, z1, opt.flr || B.PLANKS);
  // walls
  for (var y = y0; y < y0 + h; y++) {
    for (var x = x0; x <= x1; x++) for (var z = z0; z <= z1; z++) {
      if (x !== x0 && x !== x1 && z !== z0 && z !== z1) continue;
      var corner = (x === x0 || x === x1) && (z === z0 || z === z1);
      w.setF(x, y, z, (y === y0 || corner) ? beam : wall);
    }
  }
  // window holes
  var my = y0 + 1 + ((h / 2) | 0);
  w.setF(x0 + ((wd / 2) | 0), my, z0, B.GLASS, true);
  w.setF(x0 + ((wd / 2) | 0) + 1, my, z0, B.GLASS, true);
  w.setF(x0 + ((wd / 2) | 0), my, z1, B.GLASS, true);
  // door gap on z0 side
  var dx = x0 + ((wd / 2) | 0);
  w.setF(dx, y0, z0, B.AIR, true); w.setF(dx, y0 + 1, z0, B.AIR, true);
  w.setF(dx, y0, z0 - 1, B.DOOR_L, true); w.setF(dx, y0 + 1, z0 - 1, B.DOOR_U, true);
  w.meta[dx + ',' + y0 + ',' + (z0 - 1)] = { f: 2 };
  w.meta[dx + ',' + (y0 + 1) + ',' + (z0 - 1)] = { f: 2 };
  // roof
  for (var rx = -1; rx <= wd; rx++) {
    var ry = y0 + h + Math.max(0, Math.min(rx + 1, wd - rx));
    for (var rz = -1; rz <= dp; rz++) w.setF(x0 + rx, ry, z0 + rz, roofI);
  }
  // interior torch
  w.setF(x0 + 1, y0 + h - 2, z1 - 1, B.TORCH);
  return { x0: x0, y0: y0, z0: z0, x1: x1, z1: z1, doorX: dx, doorZ: z0 - 1 };
};
SK.signAt = function (w, x, y, z, face, lines) {
  w.setF(x, y, z, B.SIGN);
  w.meta[x + ',' + y + ',' + z] = { f: face };
  w.be[x + ',' + y + ',' + z] = { type: 'sign', text: lines, face: face };
};
SK.chestAt = function (w, x, y, z, face, items) {
  w.setF(x, y, z, B.CHEST);
  w.meta[x + ',' + y + ',' + z] = { f: face };
  w.be[x + ',' + y + ',' + z] = { type: 'chest', items: items || [] };
};
SK.tower = function (w, cx, cz, y0, r, h, mat) {
  for (var y = y0; y < y0 + h; y++) {
    for (var x = -r; x <= r; x++) for (var z = -r; z <= r; z++) {
      var d = Math.sqrt(x * x + z * z);
      if (d < r - 0.4) continue;
      if (d <= r + 0.2) w.setF(cx + x, y, cz + z, mat);
    }
  }
  // crenellation
  for (var a = 0; a < 16; a++) {
    var ax = Math.round(Math.cos(a / 16 * Math.PI * 2) * r), az = Math.round(Math.sin(a / 16 * Math.PI * 2) * r);
    if (a % 2 === 0) w.setF(cx + ax, y0 + h, cz + az, mat);
    w.setF(cx + ax, y0 + h - 1, cz + az, mat);
  }
  // ladder inside against the north wall
  for (var ly = y0; ly < y0 + h; ly++) w.setF(cx, ly, cz - r + 1, B.LADDER);
  w.meta[cx + ',' + y0 + ',' + (cz - r + 1)] = { f: 2 };
};

// ============================================================
// tutorial world — original layout, same spirit as the classic
// guided tour: movement, mining, crafting, farming, combat, rest
// ============================================================
function buildTutorial(world, onDone) {
  var cx = (world.size / 2) | 0, cz = (world.size / 2) | 0;
  var gy = world.getSurfaceY(cx, cz);
  var y0 = gy + 1; // ground level to build on

  function flat(r) {
    for (var x = cx - r; x <= cx + r; x++) for (var z = cz - r; z <= cz + r; z++) {
      var top = world.getSurfaceY(x, z);
      for (var y = top + 1; y <= y0 + 6; y++) world.setF(x, y, z, B.AIR);
      if (top < y0 - 1) { for (var y2 = top + 1; y2 < y0; y2++) world.setF(x, y2, z, B.DIRT); world.setF(x, y0 - 1, z, B.GRASS); }
      else if (top > y0 - 1) for (var y3 = y0 - 1; y3 <= top; y3++) world.setF(x, y3, z, y3 === y0 - 1 ? B.GRASS : B.AIR);
    }
  }
  flat(34);

  // ---- spawn plaza ----
  SK.floor(world, cx - 4, y0 - 1, cz - 4, cx + 4, cz + 4, B.GRASS);
  SK.signAt(world, cx - 3, y0, cz - 3, 3, ['Welcome!', 'WASD move, mouse look', 'LMB mine, RMB use', 'Follow the path!']);
  SK.signAt(world, cx + 3, y0, cz - 3, 3, ['This world teaches', 'the basics.', 'Each station ahead', 'has its own sign.']);
  SK.chestAt(world, cx, y0, cz - 5, 0, [
    { id: B.TORCH, n: 6 }, { id: IT.bread, n: 4 }, { id: B.PLANKS, n: 8 }
  ]);
  world.spawn = { x: cx + 0.5, y: y0 + 1, z: cz + 0.5 };

  // path stones (glowstone-lite trail of planks)
  function path(x0, z0, x1, z1) {
    var steps = Math.max(Math.abs(x1 - x0), Math.abs(z1 - z0));
    if (steps < 1) steps = 1;
    for (var i = 0; i <= steps; i++) {
      var px = x0 + (x1 - x0) * i / steps, pz = z0 + (z1 - z0) * i / steps;
      var pxr = Math.round(px), pzr = Math.round(pz);
      var ty = world.getSurfaceY(pxr, pzr);
      world.setF(pxr, ty, pzr, B.SLAB_COBBLE);
    }
  }

  // ---- station 1: movement parkour (east) ----
  (function () {
    var sx = cx + 14, sz = cz;
    SK.signAt(world, sx, y0, sz - 3, 3, ['Station: Movement', 'SPACE to jump.', 'Cross the pillars', 'to reach the chest!']);
    var px = sx, pz = sz;
    var rngT = mulberry32(1234);
    for (var i = 0; i < 7; i++) {
      px += 2 + ((rngT() * 2) | 0);
      pz += ((rngT() * 5) | 0) - 2;
      var hgt = 1 + ((rngT() * 3) | 0);
      SK.box(world, 0, px, y0, pz, px, y0 + hgt - 1, pz, B.LOG);
    }
    var ex = px + 3;
    SK.box(world, 0, ex, y0, pz - 2, ex + 2, y0 + 3, pz + 2, B.GRASS);
    SK.chestAt(world, ex + 1, y0 + 1, pz, 0, [{ id: IT.apple, n: 3 }, { id: IT.stick, n: 4 }]);
    path(cx + 4, cz, sx - 2, sz);
  })();

  // ---- station 2: the mine (west) ----
  (function () {
    var sx = cx - 14, sz = cz;
    SK.signAt(world, sx + 2, y0, sz - 3, 3, ['Station: Mining', 'Hold LMB to dig.', 'Better tools dig', 'faster. Mind the dark!']);
    // entrance pit
    for (var d = 0; d < 6; d++) {
      var xx = sx - d, yy = y0 - 1 - (d / 2 | 0);
      SK.box(world, 0, xx - 1, yy, sz - 1, xx + 1, yy + 3, sz + 1, B.AIR);
      if (d % 3 === 0) { world.setF(xx, yy + 3, sz - 1, B.TORCH); }
    }
    // tunnel with supports + ores
    var tx = sx - 5, tz = sz, ty = y0 - 3;
    for (var t = 0; t < 14; t++) {
      var ax = tx - t, az = tz + ((t / 5) | 0) * ((t % 10 < 5) ? 1 : -1);
      SK.box(world, 0, ax - 1, ty, az - 1, ax + 1, ty + 2, az + 1, B.AIR);
      if (t % 4 === 2) {
        world.setF(ax, ty + 3, az - 1, B.LOG); world.setF(ax, ty + 3, az + 1, B.LOG);
        world.setF(ax, ty + 3, az, B.PLANKS);
        world.setF(ax, ty + 2, az - 1, B.TORCH);
      }
    }
    // ore pockets in the tunnel walls
    var ro = mulberry32(777);
    for (var o = 0; o < 10; o++) {
      var ox = tx - 2 - ((ro() * 12) | 0), oz = tz + ((ro() * 6) | 0) - 3, oy = ty + ((ro() * 3) | 0);
      var ore = o < 5 ? B.COAL_ORE : (o < 8 ? B.IRON_ORE : B.GOLD_ORE);
      SK.box(world, 0, ox, oy, oz, ox + 1, oy + 1, oz + 1, ore);
    }
    SK.chestAt(world, tx - 15, ty + 1, tz, 1, [{ id: IT.pickaxe_wood, n: 1 }, { id: B.TORCH, n: 4 }]);
    path(cx - 4, cz, sx + 2, sz);
  })();

  // ---- station 3: crafting cottage (north) ----
  (function () {
    var sx = cx - 5, sz = cz - 26;
    SK.signAt(world, sx + 4, y0, sz + 5, 2, ['Station: Crafting', 'Press E for your', 'recipe book. Gather', 'materials, then craft!']);
    var c = SK.cottage(world, sx, y0, sz, 10, 8, { roof: B.WOOL_RED });
    world.setF(sx + 2, y0, sz + 6, B.CRAFTING);
    world.setF(sx + 4, y0, sz + 6, B.FURNACE);
    world.meta[(sx + 4) + ',' + y0 + ',' + (sz + 6)] = { f: 0 };
    world.be[(sx + 4) + ',' + y0 + ',' + (sz + 6)] = { type: 'furnace', in: null, fuel: null, out: null, cook: 0, fuelLeft: 0, fuelMax: 1 };
    SK.chestAt(world, sx + 6, y0, sz + 6, 0, [
      { id: B.LOG, n: 12 }, { id: B.COBBLE, n: 16 }, { id: IT.stick, n: 6 }
    ]);
    SK.signAt(world, sx + 2, y0 + 1, sz + 6, 0, ['Craft planks, then', 'a crafting table,', 'then tools. Tabs on', 'top of the recipe book.']);
    path(cx, cz - 4, sx + 4, sz + 7);
  })();

  // ---- station 4: the farm (south-east) ----
  (function () {
    var sx = cx + 18, sz = cz + 16;
    SK.signAt(world, sx - 2, y0, sz - 3, 3, ['Station: Farming', 'Use a hoe on dirt,', 'plant seeds, and wait.', 'Bonemeal speeds it up!']);
    for (var r = 0; r < 2; r++) for (var c2 = 0; c2 < 4; c2++) {
      var fx = sx + c2 * 2, fz = sz + r * 3;
      world.setF(fx, y0 - 1, fz, B.FARMLAND);
      world.setF(fx, y0, fz, B.WHEAT);
      world.meta[fx + ',' + y0 + ',' + fz] = { stage: (c2 + r * 2) % 4 };
    }
    SK.box(world, 0, sx + 8, y0 - 1, sz - 1, sx + 8, y0 - 1, sz + 5, B.WATER);
    SK.chestAt(world, sx - 2, y0, sz + 6, 0, [
      { id: IT.hoe_wood, n: 1 }, { id: IT.seeds, n: 6 }, { id: IT.bread, n: 2 }, { id: IT.bonemeal, n: 4 }
    ]);
    path(cx + 4, cz + 4, sx - 1, sz - 1);
  })();

  // ---- station 5: night shelter (south) ----
  (function () {
    var sx = cx - 4, sz = cz + 22;
    SK.signAt(world, sx + 4, y0, sz - 4, 3, ['Station: Shelter', 'Monsters come at', 'night. Sleep in a', 'bed to skip to dawn.']);
    var c = SK.cottage(world, sx, y0, sz, 8, 7, { roof: B.WOOL_BLUE, wall: B.PLANKS });
    world.setF(sx + 5, y0, sz + 5, B.BED_FOOT); world.setF(sx + 5, y0, sz + 4, B.BED_HEAD);
    world.meta[(sx + 5) + ',' + y0 + ',' + (sz + 5)] = { f: 0 };
    world.meta[(sx + 5) + ',' + y0 + ',' + (sz + 4)] = { f: 0 };
    SK.chestAt(world, sx + 1, y0, sz + 5, 0, [{ id: IT.bed_item, n: 1 }, { id: B.TORCH, n: 6 }]);
    path(cx - 3, cz + 4, sx + 3, sz - 2);
  })();

  // ---- station 6: combat ring (south-west) ----
  (function () {
    var sx = cx - 24, sz = cz + 14;
    SK.signAt(world, sx + 4, y0, sz - 8, 3, ['Station: Combat', 'Sword: LMB attack.', 'Bow: hold RMB, aim,', 'release to fire.']);
    // fenced ring
    for (var a = 0; a < 28; a++) {
      var wx = sx + Math.round(Math.cos(a / 28 * Math.PI * 2) * 6);
      var wz = sz + Math.round(Math.sin(a / 28 * Math.PI * 2) * 6);
      world.setF(wx, y0, wz, B.FENCE);
    }
    SK.chestAt(world, sx, y0, sz, 0, [
      { id: IT.sword_stone, n: 1 }, { id: IT.bow, n: 1 }, { id: IT.arrow, n: 16 },
      { id: IT.helmet_leather, n: 1 }, { id: IT.boots_leather, n: 1 }
    ]);
    path(cx - 4, cz + 3, sx + 4, sz - 5);
  })();

  // ---- station 7: lookout tower (north-east) ----
  (function () {
    var sx = cx + 22, sz = cz - 18;
    SK.signAt(world, sx + 3, y0, sz + 5, 2, ['Station: Building', 'Stack blocks to', 'climb. Ladders let', 'you go up and down.']);
    SK.tower(world, sx, sz, y0, 3, 9, B.COBBLE);
    SK.chestAt(world, sx, y0 + 9, sz + 1, 0, [
      { id: B.COBBLE, n: 24 }, { id: B.PLANKS, n: 12 }, { id: B.LADDER, n: 6 }
    ]);
    path(cx + 4, cz - 4, sx + 2, sz + 6);
  })();

  // refresh columns we touched
  for (var x = cx - 40; x <= cx + 40; x++) for (var z = cz - 40; z <= cz + 40; z++) world.computeHmap(x, z);
  world.findSpawn();
  world.spawn = { x: cx + 0.5, y: y0 + 1, z: cz + 0.5 };
  onDone();
}

// ============================================================
// Battle arenas — three original symmetrical maps
// ============================================================
var BATTLE_MAPS = [
  { key: 'fortress', name: 'Fortress', desc: 'A stone keep ringed by towers' },
  { key: 'cavern', name: 'Cavern', desc: 'Fights below, in the dark' },
  { key: 'atoll', name: 'Atoll', desc: 'Islands in a shallow sea' }
];

var BATTLE_LOOT = {
  // [itemIdKey, min, max, weight]
  pod: [
    ['sword_wood', 1, 1, 6], ['bread', 2, 3, 6], ['torch', 4, 8, 4], ['PLANKS', 8, 16, 4],
    ['helmet_leather', 1, 1, 3], ['boots_leather', 1, 1, 3], ['axe_stone', 1, 1, 2]
  ],
  edge: [
    ['sword_stone', 1, 1, 5], ['sword_iron', 1, 1, 2], ['chestplate_leather', 1, 1, 4],
    ['leggings_leather', 1, 1, 4], ['helmet_iron', 1, 1, 2], ['beef_cooked', 2, 3, 4],
    ['bow', 1, 1, 2], ['arrow', 6, 12, 3], ['pickaxe_stone', 1, 1, 2], ['COBBLE', 12, 24, 4]
  ],
  center: [
    ['sword_iron', 1, 1, 4], ['chestplate_iron', 1, 1, 3], ['leggings_iron', 1, 1, 3],
    ['helmet_iron', 1, 1, 3], ['boots_iron', 1, 1, 3], ['golden_apple', 1, 2, 2],
    ['bow', 1, 1, 3], ['arrow', 10, 16, 3], ['sword_diamond', 1, 1, 1], ['chestplate_diamond', 1, 1, 1]
  ]
};

function rollLoot(rng, tier) {
  var table = BATTLE_LOOT[tier], items = [];
  var rolls = tier === 'pod' ? 2 : (tier === 'edge' ? 3 : 3);
  var totalW = 0;
  for (var i = 0; i < table.length; i++) totalW += table[i][3];
  for (var r = 0; r < rolls; r++) {
    var pick = rng() * totalW, acc = 0, chosen = null;
    for (var j = 0; j < table.length; j++) {
      acc += table[j][3];
      if (pick <= acc) { chosen = table[j]; break; }
    }
    if (!chosen) chosen = table[0];
    var n = chosen[1] + ((rng() * (chosen[2] - chosen[1] + 1)) | 0);
    items.push({ id: iid(chosen[0]), n: n });
  }
  return items;
}

WG.genBattle = function (world, mapId, onProg, onDone) {
  var SZ = world.size; // 112
  var seed = world.seed ^ 0xBA771E;
  var rng = mulberry32(seed);
  var SEA = world.sea;
  var CX = SZ / 2, CZ = SZ / 2;
  var FLOOR = 64;
  var spawns = [];

  function baseShell(floorId) {
    // bedrock box + floor + clear interior + glowstone rim walls
    SK.box(world, 0, 0, 0, 0, SZ - 1, 4, SZ - 1, B.BEDROCK);
    SK.box(world, 0, 0, 5, 0, SZ - 1, world.h - 2, SZ - 1, B.AIR);
    SK.floor(world, 1, FLOOR, 1, SZ - 2, SZ - 2, floorId);
    // arena walls
    for (var x = 1; x < SZ - 1; x++) for (var z = 1; z < SZ - 1; z++) {
      if (x > 3 && x < SZ - 4 && z > 3 && z < SZ - 4) continue;
      if (x <= 3 || x >= SZ - 4 || z <= 3 || z >= SZ - 4) {
        for (var y = FLOOR + 1; y <= FLOOR + 24; y++) {
          var edge = (x <= 1 || x >= SZ - 2 || z <= 1 || z >= SZ - 2);
          world.setF(x, y, z, edge ? B.BEDROCK : B.GLASS);
        }
      }
    }
  }
  function spawnRing(r, y) {
    spawns = [];
    for (var i = 0; i < 8; i++) {
      var a = i / 8 * Math.PI * 2 + Math.PI / 8;
      spawns.push([CX + Math.cos(a) * r, y, CZ + Math.sin(a) * r]);
    }
  }
  function chest(x, y, z, tier) {
    world.setF(x, y, z, B.CHEST);
    world.meta[x + ',' + y + ',' + z] = { f: ((Math.atan2(CZ - z, CX - x) / (Math.PI / 2)) + 2) | 0 };
    world.be[x + ',' + y + ',' + z] = { type: 'chest', loot: tier, items: rollLoot(rng, tier), battle: true };
  }
  function chestCluster(x, y, z, tier, n) {
    var placed = 0, tries = 0;
    while (placed < n && tries < 40) {
      tries++;
      var ox = x + ((rng() * 5) | 0) - 2, oz = z + ((rng() * 5) | 0) - 2;
      var oy = world.getSurfaceY(ox, oz);
      if (oy > 0 && oy < world.h - 2) { chest(ox, oy + 1, oz, tier); placed++; }
    }
  }

  var tasks = [];
  if (mapId === 0) {
    // ---- Fortress ----
    tasks.push(function () {
      baseShell(B.GRASS);
      // central keep
      SK.box(world, 0, CX - 7, FLOOR + 1, CZ - 7, CX + 7, FLOOR + 5, CZ + 7, B.STONEBRICK);
      SK.box(world, 0, CX - 6, FLOOR + 1, CZ - 6, CX + 6, FLOOR + 8, CZ + 6, B.AIR);
      // interior floors + ladders (against the west wall)
      SK.floor(world, CX - 6, FLOOR + 3, CZ - 6, CX + 6, CZ + 6, B.PLANKS);
      SK.floor(world, CX - 6, FLOOR + 6, CZ - 6, CX + 6, CZ + 6, B.PLANKS);
      for (var y = FLOOR + 1; y <= FLOOR + 7; y++) { world.setF(CX - 6, y, CZ - 5, B.LADDER); world.meta[(CX - 6) + ',' + y + ',' + (CZ - 5)] = { f: 1 }; }
      // doorways
      SK.box(world, 0, CX - 1, FLOOR + 1, CZ - 7, CX + 1, FLOOR + 3, CZ - 7, B.AIR);
      SK.box(world, 0, CX - 1, FLOOR + 1, CZ + 7, CX + 1, FLOOR + 3, CZ + 7, B.AIR);
      SK.box(world, 0, CX - 7, FLOOR + 1, CZ - 1, CX - 7, FLOOR + 3, CZ + 1, B.AIR);
      SK.box(world, 0, CX + 7, FLOOR + 1, CZ - 1, CX + 7, FLOOR + 3, CZ + 1, B.AIR);
      // battlements
      for (var a = 0; a < 40; a++) {
        var wx = CX + Math.round(Math.cos(a / 40 * Math.PI * 2) * 7), wz = CZ + Math.round(Math.sin(a / 40 * Math.PI * 2) * 7);
        if (a % 2 === 0) world.setF(wx, FLOOR + 6, wz, B.STONEBRICK);
      }
      // corner towers
      var corners = [[20, 20], [SZ - 21, 20], [20, SZ - 21], [SZ - 21, SZ - 21]];
      for (var t = 0; t < corners.length; t++) SK.tower(world, corners[t][0], corners[t][1], FLOOR + 1, 3, 7, B.COBBLE);
      // bridges from towers toward keep
      SK.floor(world, CX - 12, FLOOR + 3, CZ - 1, CX - 8, CZ + 1, B.PLANKS);
      SK.floor(world, CX + 8, FLOOR + 3, CZ - 1, CX + 12, CZ + 1, B.PLANKS);
      SK.floor(world, CX - 1, FLOOR + 3, CZ - 12, CX + 1, CZ - 8, B.PLANKS);
      SK.floor(world, CX - 1, FLOOR + 3, CZ + 8, CX + 1, CZ + 12, B.PLANKS);
      // torches
      for (var x = 8; x < SZ - 8; x += 16) for (var z = 8; z < SZ - 8; z += 16) {
        var sy = world.getSurfaceY(x, z); if (sy > 0) world.setF(x, sy + 1, z, B.TORCH);
      }
      spawnRing(38, FLOOR + 2);
    });
    tasks.push(function () {
      chestCluster(CX, FLOOR + 1, CZ, 'center', 4);
      chestCluster(CX, FLOOR + 4, CZ, 'center', 3);
      chestCluster(CX, FLOOR + 7, CZ, 'center', 2);
      chestCluster(20, FLOOR + 8, 20, 'edge', 2); chestCluster(SZ - 21, FLOOR + 8, 20, 'edge', 2);
      chestCluster(20, FLOOR + 8, SZ - 21, 'edge', 2); chestCluster(SZ - 21, FLOOR + 8, SZ - 21, 'edge', 2);
      chestCluster(CX - 28, FLOOR + 1, CZ, 'edge', 2); chestCluster(CX + 28, FLOOR + 1, CZ, 'edge', 2);
      chestCluster(CX, FLOOR + 1, CZ - 28, 'edge', 2); chestCluster(CX, FLOOR + 1, CZ + 28, 'edge', 2);
      for (var i = 0; i < spawns.length; i++) chest(spawns[i][0] + 2, FLOOR + 1, spawns[i][2] + 2, 'pod');
    });
  } else if (mapId === 1) {
    // ---- Cavern ----
    tasks.push(function () {
      baseShell(B.STONE);
      // rock ceiling
      SK.box(world, 0, 2, FLOOR + 16, 2, SZ - 3, FLOOR + 24, SZ - 3, B.STONE);
      SK.box(world, 0, 4, FLOOR + 12, 4, SZ - 5, FLOOR + 17, SZ - 5, B.STONE);
      // lava pools near the rim
      SK.floor(world, 10, FLOOR, 10, 18, 18, B.LAVA);
      SK.floor(world, SZ - 19, FLOOR, SZ - 19, SZ - 11, SZ - 11, B.LAVA);
      SK.floor(world, 10, FLOOR, SZ - 19, 18, SZ - 11, B.LAVA);
      SK.floor(world, SZ - 19, FLOOR, 10, SZ - 11, 18, B.LAVA);
      // pillars
      var rr = mulberry32(seed ^ 0x91);
      for (var p = 0; p < 10; p++) {
        var px = 16 + ((rr() * (SZ - 32)) | 0), pz = 16 + ((rr() * (SZ - 32)) | 0);
        if (Math.abs(px - CX) < 10 && Math.abs(pz - CZ) < 10) continue;
        var r2 = 2 + ((rr() * 2) | 0), h2 = 6 + ((rr() * 8) | 0);
        for (var y = 1; y <= h2; y++) for (var x = -r2; x <= r2; x++) for (var z = -r2; z <= r2; z++) {
          if (x * x + z * z <= r2 * r2) world.setF(px + x, FLOOR + y, pz + z, B.STONE);
        }
        if (rr() < 0.4) for (var dy = 0; dy < 3; dy++) world.setF(px, FLOOR + h2 + dy, pz, B.GLOWSTONE);
      }
      // central raised dais
      SK.box(world, 0, CX - 5, FLOOR + 1, CZ - 5, CX + 5, FLOOR + 2, CZ + 5, B.COBBLE);
      SK.box(world, 0, CX - 4, FLOOR + 3, CZ - 4, CX + 4, FLOOR + 3, CZ + 4, B.AIR);
      // ore veins for flavor
      for (var o = 0; o < 24; o++) {
        var ox = 8 + ((rr() * (SZ - 16)) | 0), oz = 8 + ((rr() * (SZ - 16)) | 0);
        var oy = FLOOR + 4 + ((rr() * 8) | 0);
        world.setF(ox, oy, oz, [B.COAL_ORE, B.IRON_ORE, B.REDSTONE_ORE, B.GOLD_ORE][(rr() * 4) | 0]);
      }
      // sparse torches + glowstone
      for (var x = 12; x < SZ - 12; x += 20) for (var z = 12; z < SZ - 12; z += 20) {
        var sy = world.getSurfaceY(x, z); if (sy > 0) world.setF(x, sy + 1, z, B.TORCH);
      }
      for (var g = 0; g < 8; g++) {
        var gx = 10 + ((rr() * (SZ - 20)) | 0), gz = 10 + ((rr() * (SZ - 20)) | 0);
        world.setF(gx, FLOOR + 15, gz, B.GLOWSTONE);
      }
      spawnRing(38, FLOOR + 2);
    });
    tasks.push(function () {
      chestCluster(CX, FLOOR + 3, CZ, 'center', 5);
      chestCluster(24, FLOOR + 1, CZ, 'edge', 2); chestCluster(SZ - 25, FLOOR + 1, CZ, 'edge', 2);
      chestCluster(CX, FLOOR + 1, 24, 'edge', 2); chestCluster(CX, FLOOR + 1, SZ - 25, 'edge', 2);
      for (var i = 0; i < 8; i++) {
        var a = i / 8 * Math.PI * 2 + Math.PI / 8;
        var sx = (CX + Math.cos(a) * 30) | 0, sz = (CZ + Math.sin(a) * 30) | 0;
        chestCluster(sx, FLOOR + 1, sz, 'edge', 1);
      }
      for (var s = 0; s < spawns.length; s++) chest(spawns[s][0] + 2, FLOOR + 1, spawns[s][2] + 2, 'pod');
    });
  } else {
    // ---- Atoll ----
    tasks.push(function () {
      baseShell(B.SAND);
      // sea inside the walls
      for (var x = 4; x < SZ - 4; x++) for (var z = 4; z < SZ - 4; z++) {
        var dx = x - CX, dz = z - CZ, d = Math.sqrt(dx * dx + dz * dz);
        if (d > 30) {
          SK.box(world, 0, x, FLOOR - 2, z, x, FLOOR, z, B.WATER);
        }
      }
      // ring island
      for (var x2 = 4; x2 < SZ - 4; x2++) for (var z2 = 4; z2 < SZ - 4; z2++) {
        var dx2 = x2 - CX, dz2 = z2 - CZ, d2 = Math.sqrt(dx2 * dx2 + dz2 * dz2);
        if (d2 > 24 && d2 < 31) {
          world.setF(x2, FLOOR, z2, B.SAND);
          world.setF(x2, FLOOR + 1, z2, B.SAND);
        }
      }
      // center island
      for (var x3 = 4; x3 < SZ - 4; x3++) for (var z3 = 4; z3 < SZ - 4; z3++) {
        var dx3 = x3 - CX, dz3 = z3 - CZ, d3 = Math.sqrt(dx3 * dx3 + dz3 * dz3);
        if (d3 < 17) {
          world.setF(x3, FLOOR, z3, B.SAND);
          if (d3 < 14) { world.setF(x3, FLOOR + 1, z3, B.GRASS); world.setF(x3, FLOOR + 2, z3, B.AIR); }
        }
      }
      // palm-ish trees on the center island
      var rt = mulberry32(seed ^ 0xA701);
      for (var t = 0; t < 6; t++) {
        var a = rt() * Math.PI * 2, rr2 = 4 + rt() * 8;
        var tx = (CX + Math.cos(a) * rr2) | 0, tz = (CZ + Math.sin(a) * rr2) | 0;
        var th = 5 + ((rt() * 2) | 0);
        for (var h = 0; h < th; h++) world.setF(tx, FLOOR + 2 + h, tz, B.LOG);
        for (var dx4 = -2; dx4 <= 2; dx4++) for (var dz4 = -2; dz4 <= 2; dz4++) {
          if (dx4 * dx4 + dz4 * dz4 > 5) continue;
          world.setF(tx + dx4, FLOOR + 2 + th, tz + dz4, B.LEAVES);
        }
      }
      // center hut
      var c = SK.cottage(world, CX - 3, FLOOR + 2, CZ - 3, 7, 6, { roof: B.WOOL_BROWN });
      // bridges from ring to center
      SK.floor(world, CX, FLOOR + 1, CZ - 16, CX, CZ - 24, B.PLANKS);
      SK.floor(world, CX - 1, FLOOR + 1, CZ - 16, CX - 1, CZ - 24, B.PLANKS);
      SK.floor(world, CX, FLOOR + 1, CZ + 16, CX, CZ + 24, B.PLANKS);
      SK.floor(world, CX - 1, FLOOR + 1, CZ + 16, CX - 1, CZ + 24, B.PLANKS);
      SK.floor(world, CX - 16, FLOOR + 1, CZ, CX - 24, CZ, B.PLANKS);
      SK.floor(world, CX - 16, FLOOR + 1, CZ - 1, CX - 24, CZ - 1, B.PLANKS);
      SK.floor(world, CX + 16, FLOOR + 1, CZ, CX + 24, CZ, B.PLANKS);
      SK.floor(world, CX + 16, FLOOR + 1, CZ - 1, CX + 24, CZ - 1, B.PLANKS);
      spawnRing(27, FLOOR + 2);
    });
    tasks.push(function () {
      chestCluster(CX, FLOOR + 2, CZ, 'center', 4);
      chestCluster(CX - 10, FLOOR + 2, CZ - 10, 'center', 2);
      chestCluster(CX + 10, FLOOR + 2, CZ + 10, 'center', 2);
      chestCluster(CX - 10, FLOOR + 2, CZ + 10, 'edge', 2);
      chestCluster(CX + 10, FLOOR + 2, CZ - 10, 'edge', 2);
      for (var i = 0; i < 8; i++) {
        var a = i / 8 * Math.PI * 2 + Math.PI / 8;
        chest((CX + Math.cos(a) * 27) | 0, FLOOR + 2, (CZ + Math.sin(a) * 27) | 0, 'pod');
      }
    });
  }

  var i = 0;
  function step() {
    if (i < tasks.length) { tasks[i](); i++; if (onProg) onProg('Building arena', i / tasks.length); requestAnimationFrame(step); return; }
    // finalize columns
    for (var x = 0; x < SZ; x++) for (var z = 0; z < SZ; z++) world.computeHmap(x, z);
    world.battle = { spawns: spawns, mapId: mapId, map: BATTLE_MAPS[mapId] };
    world.spawn = { x: spawns[0][0], y: spawns[0][1], z: spawns[0][2] };
    onDone();
  }
  requestAnimationFrame(step);
};

WG.ROLL_LOOT = rollLoot;
WG.BATTLE_MAPS = BATTLE_MAPS;
window.WG = WG;
window.SK = SK;
window.BATTLE_LOOT = BATTLE_LOOT;

</script>
<script>
// ============================================================
// world.js — finite world storage, light engine (BFS sky/block),
// raycast, block entities, simple fluids, localStorage saves
// ============================================================
'use strict';

var LS = {
  get: function (k, d) {
    try { var v = localStorage.getItem(k); return v === null ? d : JSON.parse(v); } catch (e) { return d; }
  },
  set: function (k, v) {
    try { localStorage.setItem(k, JSON.stringify(v)); return true; } catch (e) { return false; }
  },
  del: function (k) { try { localStorage.removeItem(k); } catch (e) { } }
};

var DUNGEON_LOOT = [
  ['iron_ingot', 1, 4, 4], ['bread', 1, 2, 4], ['coal', 2, 6, 3], ['string', 1, 4, 3],
  ['redstone_dust', 2, 5, 2], ['apple', 1, 2, 2], ['bone',2, 4, 2], ['gunpowder', 1, 3, 1],
  ['golden_apple', 1, 1, 0.5], ['bucket', 1, 1, 0.5], ['saddle_placeholder', 0, 0, 0]
];

function World(opts) {
  opts = opts || {};
  this.size = opts.size || 864;
  this.h = 128;
  this.sea = 62;
  this.seed = opts.seed || ((Math.random() * 0x7fffffff) | 0);
  this.name = opts.name || 'World';
  this.mode = opts.mode || 'survival';   // survival | creative | tutorial | battle
  this.diff = opts.diff || 2;            // 0 peaceful .. 3 hard
  this.blocks = new Uint8Array(this.size * this.size * this.h);
  this.biome = new Uint8Array(this.size * this.size);
  this.hmap = new Uint8Array(this.size * this.size);
  this.meta = {};
  this.be = {};
  this.edits = [];
  this.light = {};
  this.lit = {};
  this.dirty = {};
  this.time = 7000;         // world ticks (24000 = full day, starts morning)
  this.spawn = { x: this.size / 2, y: 80, z: this.size / 2 };
  this.rain = false;
  this.thunder = false;
  this.stats = { mined: 0, placed: 0, crafted: 0, kills: 0, deaths: 0, distance: 0, playtime: 0, craftedItems: {} };
  this.fallQ = [];
  this.fluidQ = [];
  this._spreadBudget = 0;
  this.activeChunks = {};   // maintained by renderer
  this.version = 1;
}

World.prototype.idx = function (x, y, z) { return (x * this.size + z) * this.h + y; };

World.prototype.in = function (x, y, z) {
  return x >= 0 && z >= 0 && x < this.size && z < this.size && y >= 0 && y < this.h;
};

// outside horizontally = bedrock wall, outside vertically = air
World.prototype.get = function (x, y, z) {
  if (y < 0) return B.BEDROCK;
  if (y >= this.h) return B.AIR;
  if (x < 0 || z < 0 || x >= this.size || z >= this.size) return B.BEDROCK;
  return this.blocks[(x * this.size + z) * this.h + y];
};

// gen-time setter (force by default)
World.prototype.setF = function (x, y, z, id, force) {
  if (x < 0 || z < 0 || x >= this.size || z >= this.size || y < 0 || y >= this.h) return;
  var i = (x * this.size + z) * this.h + y;
  if (force !== false) { this.blocks[i] = id; return; }
  var cur = this.blocks[i];
  if (cur === B.AIR || BD[cur].cross || BD[cur].replaceable) this.blocks[i] = id;
};

World.prototype.getMeta = function (x, y, z) { return this.meta[x + ',' + y + ',' + z]; };
World.prototype.setMeta = function (x, y, z, m) {
  if (m === null || m === undefined) delete this.meta[x + ',' + y + ',' + z];
  else this.meta[x + ',' + y + ',' + z] = m;
};

// ---------------- hmap / surface ----------------
World.prototype.computeHmap = function (x, z) {
  if (x < 0 || z < 0 || x >= this.size || z >= this.size) return;
  var base = (x * this.size + z) * this.h;
  var blocks = this.blocks;
  for (var y = this.h - 1; y >= 0; y--) {
    if (BD[blocks[base + y]].opaque) { this.hmap[x * this.size + z] = y; return; }
  }
  this.hmap[x * this.size + z] = 0;
};

World.prototype.getSurfaceY = function (x, z) {
  if (x < 0 || z < 0 || x >= this.size || z >= this.size) return 0;
  var base = (x * this.size + z) * this.h;
  for (var y = this.h - 1; y > 0; y--) {
    var id = this.blocks[base + y];
    if (id !== B.AIR && !BD[id].cross) return y;
  }
  return 1;
};

World.prototype.findSpawn = function () {
  var cx = this.size >> 1, cz = this.size >> 1;
  for (var r = 0; r < 400; r += 4) {
    for (var a = 0; a < 12; a++) {
      var x = (cx + Math.cos(a / 12 * Math.PI * 2) * r) | 0, z = (cz + Math.sin(a / 12 * Math.PI * 2) * r) | 0;
      var y = this.getSurfaceY(x, z);
      if (this.get(x, y, z) === B.GRASS && y > this.sea) {
        this.spawn = { x: x + 0.5, y: y + 1, z: z + 0.5 };
        return;
      }
    }
  }
  var y2 = this.getSurfaceY(cx, cz);
  this.spawn = { x: cx + 0.5, y: y2 + 1, z: cz + 0.5 };
};

// ---------------- light engine ----------------
// per-chunk arrays: key "cx,cz" -> {sky, blk} (16*128*16)
World.prototype.lightChunk = function (cx, cz) {
  return this.light[cx + ',' + cz] || null;
};
World.prototype.allocLight = function (cx, cz) {
  var k = cx + ',' + cz;
  var L = this.light[k];
  if (!L) {
    L = { sky: new Uint8Array(16 * 16 * 128), blk: new Uint8Array(16 * 16 * 128) };
    this.light[k] = L;
  }
  return L;
};

var _lcKey = null, _lcArr = null;
World.prototype._skyGet = function (x, y, z) {
  if (y < 0 || y >= this.h) return y >= this.h ? 15 : 0;
  if (x < 0 || z < 0 || x >= this.size || z >= this.size) return 15;
  var cx = x >> 4, cz = z >> 4, k = cx + ',' + cz;
  if (k !== _lcKey) { _lcKey = k; _lcArr = this.light[k]; if (!_lcArr) { _lcArr = this.allocLight(cx, cz); } }
  return _lcArr.sky[((x & 15) * 16 + (z & 15)) * 128 + y];
};
World.prototype._blkGet = function (x, y, z) {
  if (y < 0 || y >= this.h) return 0;
  if (x < 0 || z < 0 || x >= this.size || z >= this.size) return 0;
  var cx = x >> 4, cz = z >> 4, k = cx + ',' + cz;
  if (k !== _lcKey) { _lcKey = k; _lcArr = this.light[k]; if (!_lcArr) { _lcArr = this.allocLight(cx, cz); } }
  return _lcArr.blk[((x & 15) * 16 + (z & 15)) * 128 + y];
};
function lcSet(w, which, x, y, z, v) {
  if (x < 0 || z < 0 || x >= w.size || z >= w.size || y < 0 || y >= w.h) return;
  var cx = x >> 4, cz = z >> 4, k = cx + ',' + cz;
  if (k !== _lcKey) { _lcKey = k; _lcArr = w.light[k]; if (!_lcArr) { _lcArr = w.allocLight(cx, cz); } }
  _lcArr[which][((x & 15) * 16 + (z & 15)) * 128 + y] = v;
  w.dirty[cx + ',' + cz] = true;
  // touching a border dirties the neighbor mesh too
  var lx = x & 15, lz = z & 15;
  if (lx === 0) w.dirty[(cx - 1) + ',' + cz] = true;
  if (lx === 15) w.dirty[(cx + 1) + ',' + cz] = true;
  if (lz === 0) w.dirty[cx + ',' + (cz - 1)] = true;
  if (lz === 15) w.dirty[cx + ',' + (cz + 1)] = true;
}
World.prototype.skyAt = function (x, y, z) { return this._skyGet(x | 0, y | 0, z | 0); };
World.prototype.blkAt = function (x, y, z) { return this._blkGet(x | 0, y | 0, z | 0); };
World.prototype.lightAt = function (x, y, z) {
  return Math.max(this._blkGet(x | 0, y | 0, z | 0), this._skyGet(x | 0, y | 0, z | 0));
};

// light attenuation through non-opaque blocks
function skyAtt(id) {
  if (id === B.WATER) return 3;
  var d = BD[id];
  if (d.cutout && !d.cross && !d.special) return 2; // leaves
  return 0;
}

World.prototype.ensureLight = function (cx, cz) {
  var key = cx + ',' + cz;
  if (this.lit[key]) return;
  var L = this.allocLight(cx, cz);
  this.lit[key] = true;
  var w = this;
  var x0 = cx * 16, z0 = cz * 16;
  var sky = L.sky;
  // 1) vertical column pass
  for (var lx = 0; lx < 16; lx++) for (var lz = 0; lz < 16; lz++) {
    var colBase = ((x0 + lx) * w.size + (z0 + lz)) * w.h;
    var arrBase = (lx * 16 + lz) * 128;
    var level = 15;
    for (var y = 127; y >= 0; y--) {
      var id = w.blocks[colBase + y];
      if (BD[id].opaque) break;
      var at = skyAtt(id);
      if (at) level = Math.max(0, level - at);
      sky[arrBase + y] = level;
    }
  }
  // 2) seed sky BFS + block light
  var q = [];       // sky queue (encoded x<<20|z<<10|y)
  var qb = [];      // block queue
  for (var lx2 = 0; lx2 < 16; lx2++) for (var lz2 = 0; lz2 < 16; lz2++) {
    var wx = x0 + lx2, wz = z0 + lz2;
    var ab = (lx2 * 16 + lz2) * 128;
    var top = w.hmap[wx * w.size + wz];
    var startY = Math.min(127, top + 26), endY = Math.max(0, top - 18);
    for (var y2 = startY; y2 >= endY; y2--) {
      var id2 = w.get(wx, y2, wz);
      if (BD[id2].opaque) continue;
      var sv = sky[ab + y2];
      if (sv > 1) {
        // any darker transparent neighbor? then this is a seed
        if (w._skyGet(wx + 1, y2, wz) < sv - 1 || w._skyGet(wx - 1, y2, wz) < sv - 1 ||
          w._skyGet(wx, y2, wz + 1) < sv - 1 || w._skyGet(wx, y2, wz - 1) < sv - 1 ||
          w._skyGet(wx, y2 + 1, wz) < sv - 1 || w._skyGet(wx, y2 - 1, wz) < sv - 1) {
          q.push((wx << 20) | (wz << 10) | y2);
        }
      }
      var em = BD[id2].light;
      if (em > 0) {
        L.blk[ab + y2] = em;
        qb.push((wx << 20) | (wz << 10) | y2);
      }
      // pull border light in from lit neighbors
      var nb = w._blkGet(wx + 1, y2, wz);
      if (nb > 1) { if (L.blk[ab + y2] < nb - 1) { L.blk[ab + y2] = nb - 1; qb.push((wx << 20) | (wz << 10) | y2); } }
    }
  }
  this._propagate(q, 'sky');
  this._propagate(qb, 'blk');
};

World.prototype._propagate = function (queue, which) {
  var w = this;
  var head = 0;
  while (head < queue.length) {
    var e = queue[head++];
    var x = e >>> 20, z = (e >>> 10) & 1023, y = e & 1023;
    var v = which === 'sky' ? w._skyGet(x, y, z) : w._blkGet(x, y, z);
    if (v <= 1) continue;
    for (var d = 0; d < 6; d++) {
      var nx = x + (d === 0 ? 1 : d === 1 ? -1 : 0);
      var ny = y + (d === 2 ? 1 : d === 3 ? -1 : 0);
      var nz = z + (d === 4 ? 1 : d === 5 ? -1 : 0);
      if (nx < 0 || nz < 0 || nx >= w.size || nz >= w.size || ny < 0 || ny >= w.h) continue;
      var id = w.get(nx, ny, nz);
      if (BD[id].opaque) continue;
      var at = which === 'sky' ? skyAtt(id) : 0;
      var nv = v - 1 - at;
      var cur = which === 'sky' ? w._skyGet(nx, ny, nz) : w._blkGet(nx, ny, nz);
      if (cur < nv) {
        lcSet(w, which, nx, ny, nz, nv);
        if (nv > 1) queue.push((nx << 20) | (nz << 10) | ny);
      }
    }
  }
};

// removal BFS then re-propagate surviving light
World.prototype._unlight = function (x, y, z, which) {
  var w = this;
  var old = which === 'sky' ? w._skyGet(x, y, z) : w._blkGet(x, y, z);
  if (old === 0) return;
  lcSet(w, which, x, y, z, 0);
  var q = [x, y, z, old], head = 0;
  var reseed = [];
  while (head < q.length) {
    var cx2 = q[head], cy2 = q[head + 1], cz2 = q[head + 2], cv = q[head + 3]; head += 4;
    for (var d = 0; d < 6; d++) {
      var nx = cx2 + (d === 0 ? 1 : d === 1 ? -1 : 0);
      var ny = cy2 + (d === 2 ? 1 : d === 3 ? -1 : 0);
      var nz = cz2 + (d === 4 ? 1 : d === 5 ? -1 : 0);
      if (nx < 0 || nz < 0 || nx >= w.size || nz >= w.size || ny < 0 || ny >= w.h) continue;
      var nv = which === 'sky' ? w._skyGet(nx, ny, nz) : w._blkGet(nx, ny, nz);
      if (nv === 0) continue;
      if (nv < cv) {
        lcSet(w, which, nx, ny, nz, 0);
        q.push(nx, ny, nz, nv);
      } else {
        reseed.push((nx << 20) | (nz << 10) | ny);
      }
    }
  }
  this._propagate(reseed, which);
};

// recompute one column of skylight after a block change; returns list of cells whose value grew (to re-seed)
World.prototype._relightColumn = function (x, z) {
  var w = this, seeds = [];
  var base = (x * w.size + z) * w.h;
  var arrBase = ((x & 15) * 16 + (z & 15)) * 128;
  var level = 15;
  for (var y = 127; y >= 0; y--) {
    var id = w.blocks[base + y];
    if (BD[id].opaque) level = 0;
    else { var at = skyAtt(id); if (at) level = Math.max(0, level - at); }
    var cur = w._skyGet(x, y, z);
    if (level > cur) {
      lcSet(w, 'sky', x, y, z, level);
      if (level > 1) seeds.push((x << 20) | (z << 10) | y);
    } else if (level < cur) {
      // darken: run removal from this cell
      w._unlight(x, y, z, 'sky');
    }
  }
  return seeds;
};

// ---------------- gameplay set ----------------
World.prototype.set = function (x, y, z, id, opts) {
  opts = opts || {};
  if (!this.in(x, y, z)) return false;
  var i = (x * this.size + z) * this.h + y;
  var old = this.blocks[i];
  if (old === id && !opts.meta) { this.blocks[i] = id; return true; }
  this.blocks[i] = id;
  this.edits.push([x, y, z, id]);
  var key = x + ',' + y + ',' + z;
  // block entity bookkeeping
  if (old !== id) {
    var oldD = BD[old], newD = BD[id];
    // swapping furnace <-> lit furnace keeps its contents
    var sameContainer = oldD.container && oldD.container === newD.container;
    if (!sameContainer && (oldD.container || oldD.special === 'sign')) delete this.be[key];
    if (!sameContainer && newD.container === 'chest' && !this.be[key]) this.be[key] = { type: 'chest', items: [] };
    if (!sameContainer && newD.container === 'furnace' && !this.be[key]) this.be[key] = { type: 'furnace', in: null, fuel: null, out: null, cook: 0, fuelLeft: 0, fuelMax: 1 };
    if (!sameContainer && newD.special === 'sign' && !this.be[key]) this.be[key] = { type: 'sign', text: [''] };
    if (!newD.container && newD.special !== 'sign' && oldD.container) delete this.meta[key];
  }
  if (opts.meta) this.meta[key] = opts.meta;
  // lighting
  var litChunk = this.lit[(x >> 4) + ',' + (z >> 4)];
  if (litChunk) {
    var oldO = BD[old].opaque, newO = BD[id].opaque;
    var oldE = BD[old].light || 0, newE = BD[id].light || 0;
    if (oldE > 0 && oldE !== newE) this._unlight(x, y, z, 'blk');
    if (newE > 0) {
      lcSet(this, 'blk', x, y, z, newE);
      this._propagate([(x << 20) | (z << 10) | y], 'blk');
    }
    if (oldO !== newO) {
      if (newO) {
        // became opaque: kill light here + relight column below
        this._unlight(x, y, z, 'sky');
        this._unlight(x, y, z, 'blk');
        var seeds = this._relightColumn(x, z);
        if (seeds.length) this._propagate(seeds, 'sky');
      } else {
        // became transparent: column may open up
        var seeds2 = this._relightColumn(x, z);
        // pull light from neighbors
        var pull = [];
        for (var d = 0; d < 6; d++) {
          var nx = x + (d === 0 ? 1 : d === 1 ? -1 : 0);
          var ny = y + (d === 2 ? 1 : d === 3 ? -1 : 0);
          var nz = z + (d === 4 ? 1 : d === 5 ? -1 : 0);
          pull.push((nx << 20) | (nz << 10) | Math.max(0, Math.min(127, ny)));
        }
        this._propagate(pull, 'sky');
        this._propagate(pull, 'blk');
        if (seeds2.length) this._propagate(seeds2, 'sky');
      }
    }
  }
  this.computeHmap(x, z);
  // dirty meshes
  this.markDirty(x, y, z);
  // gravity + fluid follow-ups
  this.queueFollowups(x, y, z, old, id);
  return true;
};

World.prototype.markDirty = function (x, y, z) {
  var cx = x >> 4, cz = z >> 4, lx = x & 15, lz = z & 15;
  this.dirty[cx + ',' + cz] = true;
  if (lx === 0) this.dirty[(cx - 1) + ',' + cz] = true;
  if (lx === 15) this.dirty[(cx + 1) + ',' + cz] = true;
  if (lz === 0) this.dirty[cx + ',' + (cz - 1)] = true;
  if (lz === 15) this.dirty[cx + ',' + (cz + 1)] = true;
};

World.prototype.queueFollowups = function (x, y, z, old, id) {
  // check block above for gravity fall
  var above = this.get(x, y + 1, z);
  if (BD[above].gravity) this.fallQ.push([x, y + 1, z]);
  // fluids disturbed
  if (id === B.WATER || old === B.WATER || id === B.LAVA || old === B.LAVA) {
    this.fluidQ.push([x, y, z]);
    this.fluidQ.push([x + 1, y, z]); this.fluidQ.push([x - 1, y, z]);
    this.fluidQ.push([x, y, z + 1]); this.fluidQ.push([x, y, z - 1]);
  }
  if (id === B.AIR) {
    // water may flow into this hole from neighbors
    if (this.get(x + 1, y, z) === B.WATER || this.get(x - 1, y, z) === B.WATER ||
      this.get(x, y, z + 1) === B.WATER || this.get(x, y - 1, z) === B.WATER || this.get(x, y, z - 1) === B.WATER) {
      this.fluidQ.push([x, y, z]);
    }
  }
};

// ---------------- raycast ----------------
World.prototype.raycast = function (ox, oy, oz, dx, dy, dz, maxDist, wantFluid) {
  var x = Math.floor(ox), y = Math.floor(oy), z = Math.floor(oz);
  var stepX = dx > 0 ? 1 : -1, stepY = dy > 0 ? 1 : -1, stepZ = dz > 0 ? 1 : -1;
  var tdx = Math.abs(1 / (dx || 1e-9)), tdy = Math.abs(1 / (dy || 1e-9)), tdz = Math.abs(1 / (dz || 1e-9));
  var tmx = tdx * (dx > 0 ? (x + 1 - ox) : (ox - x));
  var tmy = tdy * (dy > 0 ? (y + 1 - oy) : (oy - y));
  var tmz = tdz * (dz > 0 ? (z + 1 - oz) : (oz - z));
  var fx = 0, fy = 0, fz = 0, t = 0;
  for (var it = 0; it < 256; it++) {
    var id = this.get(x, y, z);
    if (id !== B.AIR) {
      var d = BD[id];
      var hit = false;
      if (d.liquid) hit = !!wantFluid;
      else if (d.solid || d.cross || d.special) hit = true;
      if (hit) {
        return { x: x, y: y, z: z, id: id, fx: fx, fy: fy, fz: fz,
          px: ox + dx * t, py: oy + dy * t, pz: oz + dz * t, dist: t };
      }
    }
    if (tmx < tmy && tmx < tmz) { x += stepX; t = tmx; tmx += tdx; fx = -stepX; fy = 0; fz = 0; }
    else if (tmy < tmz) { y += stepY; t = tmy; tmy += tdy; fx = 0; fy = -stepY; fz = 0; }
    else { z += stepZ; t = tmz; tmz += tdz; fx = 0; fy = 0; fz = -stepZ; }
    if (t > maxDist) return null;
  }
  return null;
};

// ---------------- fluids & gravity (lightweight) ----------------
World.prototype.tickFluids = function () {
  this._spreadBudget = 90; // max new fluid cells per tick
  var q = this.fluidQ; this.fluidQ = [];
  var seen = {};
  for (var i = 0; i < q.length; i++) {
    var c = q[i];
    var k = c[0] + ',' + c[1] + ',' + c[2];
    if (seen[k]) continue; seen[k] = true;
    this._fluidCell(c[0], c[1], c[2]);
  }
};
World.prototype._fluidCell = function (x, y, z) {
  var id = this.get(x, y, z);
  if (id !== B.WATER && id !== B.LAVA) return;
  var isLava = id === B.LAVA;
  // interactions
  for (var d = 0; d < 4; d++) {
    var nx = x + (d === 0 ? 1 : d === 1 ? -1 : 0), nz = z + (d === 2 ? 1 : d === 3 ? -1 : 0);
    var nid = this.get(nx, y, nz);
    if (isLava && nid === B.WATER) { this.set(x, y, z, this.getMeta(x, y, z) ? B.COBBLE : B.OBSIDIAN); return; }
  }
  if (this._spreadBudget <= 0) return;
  var below = this.get(x, y - 1, z);
  if (below === B.AIR || (BD[below].cross && !BD[below].liquid)) {
    this.set(x, y - 1, z, id);
    if (this.getMeta(x, y - 1, z) === undefined) this.setMeta(x, y - 1, z, { fl: 1 });
    this._spreadBudget--;
    return;
  }
  // horizontal spread only when supported
  if (!BD[below].solid) return;
  var m = this.getMeta(x, y, z);
  var level = m && m.fl !== undefined ? m.fl : (isLava ? 1 : 3);
  if (level <= 0) return;
  for (var d2 = 0; d2 < 4; d2++) {
    if (this._spreadBudget <= 0) return;
    var nx2 = x + (d2 === 0 ? 1 : d2 === 1 ? -1 : 0), nz2 = z + (d2 === 2 ? 1 : d2 === 3 ? -1 : 0);
    var t = this.get(nx2, y, nz2);
    if (t === B.AIR || (BD[t].cross && BD[t].replaceable)) {
      this.set(nx2, y, nz2, id);
      this.setMeta(nx2, y, nz2, { fl: level - 1 });
      this._spreadBudget--;
    }
  }
};

World.prototype.tickGravity = function () {
  var q = this.fallQ; this.fallQ = [];
  var seen = {};
  for (var i = 0; i < q.length; i++) {
    var c = q[i], k = c[0] + ',' + c[1] + ',' + c[2];
    if (seen[k]) continue; seen[k] = true;
    var x = c[0], y = c[1], z = c[2];
    var id = this.get(x, y, z);
    if (!BD[id].gravity) continue;
    var below = this.get(x, y - 1, z);
    if (below === B.AIR || below === B.WATER || (BD[below].cross && BD[below].replaceable)) {
      this.set(x, y, z, B.AIR);
      this.set(x, y - 1, z, id);
      // chain upward
      var above = this.get(x, y + 1, z);
      if (BD[above].gravity) this.fallQ.push([x, y + 1, z]);
    }
  }
};

// ---------------- random ticks ----------------
World.prototype.randomTicks = function (playerX, playerZ) {
  var act = Object.keys(this.activeChunks);
  if (!act.length) return;
  var r = Math.random;
  for (var i = 0; i < act.length; i++) {
    var p = act[i].split(',');
    var cx = +p[0], cz = +p[1];
    for (var t = 0; t < 6; t++) {
      var x = cx * 16 + ((r() * 16) | 0), z = cz * 16 + ((r() * 16) | 0), y = (r() * 127) | 0;
      var id = this.get(x, y, z);
      if (id === B.WHEAT) {
        var m = this.getMeta(x, y, z) || { stage: 0 };
        if (m.stage < 3 && this.lightAt(x, y, z) > 7 && r() < 0.35) {
          m.stage++;
          this.set(x, y, z, id, { meta: m });
        }
      } else if (id === B.SAPLING) {
        if (r() < 0.18 && this.lightAt(x, y, z) > 8) this.growTree(x, y, z, 'oak');
      } else if (id === B.SUGARCANE) {
        var h = 1, yy = y - 1;
        while (this.get(x, yy, z) === B.SUGARCANE) { h++; yy--; }
        if (h < 3 && this.get(x, y + 1, z) === B.AIR && r() < 0.3) this.set(x, y + 1, z, B.SUGARCANE);
      } else if (id === B.CACTUS) {
        var h2 = 1, yy2 = y - 1;
        while (this.get(x, yy2, z) === B.CACTUS) { h2++; yy2--; }
        if (h2 < 3 && this.get(x, y + 1, z) === B.AIR && r() < 0.25) this.set(x, y + 1, z, B.CACTUS);
      } else if (id === B.FARMLAND) {
        // hydrate if water within 4
        var m2 = this.getMeta(x, y, z) || {};
        if (!m2.wet) {
          var wet = false;
          for (var dx = -4; dx <= 4 && !wet; dx++) for (var dz = -4; dz <= 4 && !wet; dz++) {
            if (this.get(x + dx, y, z + dz) === B.WATER) wet = true;
          }
          if (wet) this.set(x, y, z, id, { meta: { wet: true } });
        }
      }
    }
  }
};

// tree growth (matches worldgen shapes)
World.prototype.growTree = function (x, y, z, type) {
  var r = mulberry32((x * 341 + z * 173 + y * 7 + this.seed) | 0);
  var put = function (xx, yy, zz, id, force) {
    var cur = this.get(xx, yy, zz);
    if (force || cur === B.AIR || BD[cur].cross) this.set(xx, yy, zz, id);
  }.bind(this);
  var log, leaf, th;
  if (type === 'spruce') { log = B.LOG_SPRUCE; leaf = B.LEAVES_SPRUCE; th = 6 + ((r() * 3) | 0); }
  else if (type === 'birch') { log = B.LOG_BIRCH; leaf = B.LEAVES_BIRCH; th = 5 + ((r() * 2) | 0); }
  else if (type === 'jungle') { log = B.LOG_JUNGLE; leaf = B.LEAVES_JUNGLE; th = 7 + ((r() * 4) | 0); }
  else { log = B.LOG; leaf = B.LEAVES; th = 4 + ((r() * 3) | 0); }
  this.set(x, y, z, B.AIR); // remove sapling
  for (var i = 0; i < th; i++) put(x, y + i, z, log, true);
  var top = y + th;
  if (type === 'spruce') {
    put(x, top + 1, z, leaf);
    for (var dy = 0; dy >= -th + 3; dy--) {
      var rr = ((-dy) % 3 === 0) ? Math.min(2, 1 + ((-dy / 4) | 0)) : Math.min(1, ((-dy / 4) | 0));
      if (dy > -2) rr = 1;
      for (var dx = -rr; dx <= rr; dx++) for (var dz = -rr; dz <= rr; dz++) {
        if (Math.abs(dx) === rr && Math.abs(dz) === rr && rr > 1) continue;
        if (dx === 0 && dz === 0) continue;
        put(x + dx, top + dy, z + dz, leaf);
      }
    }
  } else {
    for (var dy2 = -2; dy2 <= 1; dy2++) {
      var rr2 = dy2 >= 1 ? 1 : 2;
      if (type === 'jungle' && dy2 < 1) rr2 = 3;
      for (var dx2 = -rr2; dx2 <= rr2; dx2++) for (var dz2 = -rr2; dz2 <= rr2; dz2++) {
        if (dx2 * dx2 + dz2 * dz2 > rr2 * rr2 + 1) continue;
        if (dx2 === 0 && dz2 === 0 && dy2 < 1) continue;
        put(x + dx2, top + dy2, z + dz2, leaf);
      }
    }
  }
  return true;
};

// ---------------- furnaces ----------------
World.prototype.tickFurnaces = function (dt) {
  for (var k in this.be) {
    var be = this.be[k];
    if (be.type !== 'furnace') continue;
    var p = k.split(',');
    var x = +p[0], y = +p[1], z = +p[2];
    var id = this.get(x, y, z);
    if (id !== B.FURNACE && id !== B.FURNACE_LIT) { delete this.be[k]; continue; }
    var canSmelt = be.in && SMELT[idef(be.in.id).key] !== undefined &&
      (!be.out || (be.out.id === iid(SMELT[idef(be.in.id).key]) && be.out.n < 64));
    if (be.fuelLeft <= 0 && canSmelt && be.fuel && FUEL[idef(be.fuel.id).key]) {
      be.fuelMax = FUEL[idef(be.fuel.id).key];
      be.fuelLeft = be.fuelMax;
      be.fuel.n--;
      if (be.fuel.n <= 0) be.fuel = null;
      be.dirty = true;
    }
    var lit = be.fuelLeft > 0;
    if (lit) {
      be.fuelLeft -= dt;
      if (canSmelt) {
        be.cook += dt;
        if (be.cook >= 10) {
          be.cook = 0;
          var outKey = SMELT[idef(be.in.id).key];
          if (be.out) be.out.n++;
          else be.out = { id: iid(outKey), n: 1 };
          be.in.n--;
          if (be.in.n <= 0) be.in = null;
          be.dirty = true;
          if (window.GAME && GAME.onSmelted) GAME.onSmelted(outKey);
        }
      } else be.cook = 0;
    } else be.cook = Math.max(0, be.cook - dt * 2);
    // block swap for lit texture + light
    if (lit && id === B.FURNACE) this.set(x, y, z, B.FURNACE_LIT);
    else if (!lit && id === B.FURNACE_LIT) this.set(x, y, z, B.FURNACE);
  }
};

// ---------------- explosions ----------------
World.prototype.explode = function (cx, cy, cz, r) {
  var destroyed = [];
  for (var x = Math.floor(cx - r); x <= cx + r; x++)
    for (var y = Math.floor(cy - r); y <= cy + r; y++)
      for (var z = Math.floor(cz - r); z <= cz + r; z++) {
        var dx = x + 0.5 - cx, dy = y + 0.5 - cy, dz = z + 0.5 - cz;
        var d = Math.sqrt(dx * dx + dy * dy + dz * dz);
        if (d > r * (0.8 + Math.random() * 0.3)) continue;
        var id = this.get(x, y, z);
        if (id === B.AIR || id === B.WATER || id === B.BEDROCK) continue;
        var def = BD[id];
        if (def.hard < 0) continue;
        this.set(x, y, z, B.AIR);
        if (def.noDrop || Math.random() > 0.3) destroyed.push({ x: x, y: y, z: z, id: id, drop: false });
        else destroyed.push({ x: x, y: y, z: z, id: id, drop: true });
        if (id === B.TNT) destroyed.push({ x: x, y: y, z: z, id: id, chain: true });
      }
  return destroyed;
};

// ---------------- chest loot ----------------
World.prototype.rollLootAt = function (x, y, z) {
  var be = this.be[x + ',' + y + ',' + z];
  if (!be || be.type !== 'chest' || !be.loot) return;
  if (be.items && be.items.length) return;
  var items = [];
  if (be.loot === 'dungeon') {
    var totalW = 0, i;
    for (i = 0; i < DUNGEON_LOOT.length; i++) totalW += DUNGEON_LOOT[i][3];
    var rolls = 3 + ((Math.random() * 3) | 0);
    for (i = 0; i < rolls; i++) {
      var pick = Math.random() * totalW, acc = 0;
      for (var j = 0; j < DUNGEON_LOOT.length; j++) {
        acc += DUNGEON_LOOT[j][3];
        if (pick <= acc) {
          var e = DUNGEON_LOOT[j];
          if (e[2] > 0) items.push({ id: iid(e[0]), n: e[1] + ((Math.random() * (e[2] - e[1] + 1)) | 0) });
          break;
        }
      }
    }
  }
  be.items = items;
  delete be.loot;
};

// ---------------- time ----------------
World.prototype.timeOfDay = function () { return (this.time % 24000) / 24000; }; // 0..1
World.prototype.isNight = function () { var t = this.timeOfDay(); return t > 0.52; }; // sun below horizon (dusk 0.5 -> dawn 1.0/0.0)

// ---------------- save / load ----------------
function worldIndex() { return LS.get('mcx.worlds', []); }
function saveWorldIndex(list) { LS.set('mcx.worlds', list); }

function saveWorld(world, player) {
  // compact edits: last write per position wins
  var compact = {};
  for (var i = 0; i < world.edits.length; i++) {
    var e = world.edits[i];
    compact[e[0] + ',' + e[1] + ',' + e[2]] = e[0] + ',' + e[1] + ',' + e[2] + ',' + e[3];
  }
  var editsStr = [];
  for (var k in compact) editsStr.push(compact[k]);
  var data = {
    v: 1, name: world.name, seed: world.seed, mode: world.mode, diff: world.diff,
    size: world.size, time: world.time, spawn: world.spawn,
    stats: world.stats, played: world.stats.playtime || 0,
    edits: editsStr.join(';'),
    meta: world.meta, be: world.be,
    player: player ? player.serialize() : null
  };
  var ok = LS.set('mcx.w.' + world.name, data);
  if (!ok) return false;
  var idx = worldIndex();
  var entry = null;
  for (var j = 0; j < idx.length; j++) if (idx[j].name === world.name) entry = idx[j];
  if (!entry) { entry = { name: world.name }; idx.push(entry); }
  entry.seed = world.seed; entry.mode = world.mode; entry.diff = world.diff;
  entry.size = world.size; entry.created = entry.created || Date.now();
  entry.played = world.stats.playtime || 0;
  entry.stats = world.stats;
  saveWorldIndex(idx);
  return true;
}

function loadWorldData(name) {
  return LS.get('mcx.w.' + name, null);
}

function deleteWorld(name) {
  LS.del('mcx.w.' + name);
  var idx = worldIndex(), out = [];
  for (var i = 0; i < idx.length; i++) if (idx[i].name !== name) out.push(idx[i]);
  saveWorldIndex(out);
}

function applyWorldData(world, data) {
  world.name = data.name; world.seed = data.seed; world.mode = data.mode;
  world.diff = data.diff !== undefined ? data.diff : 2;
  world.time = data.time || 800;
  if (data.spawn) world.spawn = data.spawn;
  if (data.stats) world.stats = data.stats;
  world.meta = data.meta || {};
  world.be = data.be || {};
  if (data.edits) {
    var parts = data.edits.length ? data.edits.split(';') : [];
    for (var i = 0; i < parts.length; i++) {
      var e = parts[i].split(',');
      if (e.length !== 4) continue;
      var x = +e[0], y = +e[1], z = +e[2], id = +e[3];
      if (world.in(x, y, z)) {
        world.blocks[(x * world.size + z) * world.h + y] = id;
        world.edits.push([x, y, z, id]);
        world.computeHmap(x, z);
      }
    }
  }
}

window.World = World;
window.LS = LS;
window.saveWorld = saveWorld;
window.loadWorldData = loadWorldData;
window.deleteWorld = deleteWorld;
window.applyWorldData = applyWorldData;
window.worldIndex = worldIndex;
window.DUNGEON_LOOT = DUNGEON_LOOT;

</script>
<script>
// ============================================================
// gl.js — minimal WebGL wrapper, mat4 helpers, shaders
// ============================================================
'use strict';

// ---------------- mat4 (column-major) ----------------
function m4ident() {
  var m = new Float32Array(16);
  m[0] = m[5] = m[10] = m[15] = 1;
  return m;
}
function m4mul(out, a, b) {
  var a00 = a[0], a01 = a[1], a02 = a[2], a03 = a[3],
    a10 = a[4], a11 = a[5], a12 = a[6], a13 = a[7],
    a20 = a[8], a21 = a[9], a22 = a[10], a23 = a[11],
    a30 = a[12], a31 = a[13], a32 = a[14], a33 = a[15];
  for (var i = 0; i < 4; i++) {
    var b0 = b[i * 4], b1 = b[i * 4 + 1], b2 = b[i * 4 + 2], b3 = b[i * 4 + 3];
    out[i * 4] = b0 * a00 + b1 * a10 + b2 * a20 + b3 * a30;
    out[i * 4 + 1] = b0 * a01 + b1 * a11 + b2 * a21 + b3 * a31;
    out[i * 4 + 2] = b0 * a02 + b1 * a12 + b2 * a22 + b3 * a32;
    out[i * 4 + 3] = b0 * a03 + b1 * a13 + b2 * a23 + b3 * a33;
  }
  return out;
}
function m4persp(out, fovy, aspect, near, far) {
  var f = 1 / Math.tan(fovy / 2), nf = 1 / (near - far);
  out[0] = f / aspect; out[1] = 0; out[2] = 0; out[3] = 0;
  out[4] = 0; out[5] = f; out[6] = 0; out[7] = 0;
  out[8] = 0; out[9] = 0; out[10] = (far + near) * nf; out[11] = -1;
  out[12] = 0; out[13] = 0; out[14] = 2 * far * near * nf; out[15] = 0;
  return out;
}
// builders: return fresh matrices
function m4translate(x, y, z) {
  var m = m4ident();
  m[12] = x; m[13] = y; m[14] = z;
  return m;
}
function m4rotX(a) {
  var m = m4ident(), c = Math.cos(a), s = Math.sin(a);
  m[5] = c; m[6] = s; m[9] = -s; m[10] = c;
  return m;
}
function m4rotY(a) {
  var m = m4ident(), c = Math.cos(a), s = Math.sin(a);
  m[0] = c; m[2] = -s; m[8] = s; m[10] = c;
  return m;
}
function m4rotZ(a) {
  var m = m4ident(), c = Math.cos(a), s = Math.sin(a);
  m[0] = c; m[1] = s; m[4] = -s; m[5] = c;
  return m;
}
function m4scale(x, y, z) {
  var m = m4ident();
  m[0] = x; m[5] = y; m[10] = z;
  return m;
}
function m4chain() {
  // left-to-right composition: m4chain(T, R, S) = T*R*S
  // (first argument is applied LAST to a vertex — standard scene-graph order)
  var out = m4ident();
  for (var i = 0; i < arguments.length; i++) m4mul(out, out, arguments[i]);
  return out;
}
// view matrix from camera pos + yaw/pitch (yaw around Y, pitch around X)
// Convention: pitch > 0 looks DOWN (mouse down). Basis must stay orthonormal:
// forward = (-sy*cp, -sp, -cy*cp); up = forward rotated: (-sy*sp, cp, -cy*sp)
function m4view(px, py, pz, yaw, pitch) {
  var cy = Math.cos(yaw), sy = Math.sin(yaw), cp = Math.cos(pitch), sp = Math.sin(pitch);
  // camera basis
  var fx = -sy * cp, fy = -sp, fz = -cy * cp;       // forward
  var rx = cy, ry = 0, rz = -sy;                     // right
  var ux = -sy * sp, uy = cp, uz = -cy * sp;         // up
  var m = m4ident();
  m[0] = rx; m[4] = ry; m[8] = rz;
  m[1] = ux; m[5] = uy; m[9] = uz;
  m[2] = -fx; m[6] = -fy; m[10] = -fz;
  m[12] = -(rx * px + ry * py + rz * pz);
  m[13] = -(ux * px + uy * py + uz * pz);
  m[14] = (fx * px + fy * py + fz * pz);
  return m;
}

// ---------------- GL wrapper ----------------
var GL = {
  gl: null, canvas: null, isGL2: false, uint32: false,
  MAXV: 0
};

GL.init = function (canvas) {
  GL.canvas = canvas;
  var gl = canvas.getContext('webgl2', { antialias: false, alpha: false, preserveDrawingBuffer: true });
  if (gl) { GL.isGL2 = true; GL.uint32 = true; }
  else {
    gl = canvas.getContext('webgl', { antialias: false, alpha: false, preserveDrawingBuffer: true });
    if (!gl) return false;
    GL.uint32 = !!gl.getExtension('OES_element_index_uint');
  }
  GL.gl = gl;
  gl.enable(gl.DEPTH_TEST);
  gl.depthFunc(gl.LEQUAL);
  gl.enable(gl.CULL_FACE);
  gl.cullFace(gl.BACK);
  gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
  return true;
};

GL.compile = function (type, src) {
  var gl = GL.gl;
  var s = gl.createShader(type);
  gl.shaderSource(s, src);
  gl.compileShader(s);
  if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
    console.error('Shader error:', gl.getShaderInfoLog(s), src);
    return null;
  }
  return s;
};

GL.prog = function (vsSrc, fsSrc, attribs, uniforms) {
  var gl = GL.gl;
  var vs = GL.compile(gl.VERTEX_SHADER, vsSrc);
  var fs = GL.compile(gl.FRAGMENT_SHADER, fsSrc);
  if (!vs || !fs) return null;
  var p = gl.createProgram();
  gl.attachShader(p, vs); gl.attachShader(p, fs);
  gl.linkProgram(p);
  if (!gl.getProgramParameter(p, gl.LINK_STATUS)) {
    console.error('Link error:', gl.getProgramInfoLog(p));
    return null;
  }
  var prog = { p: p, a: {}, u: {} };
  for (var i = 0; i < attribs.length; i++) prog.a[attribs[i]] = gl.getAttribLocation(p, attribs[i]);
  for (var j = 0; j < uniforms.length; j++) prog.u[uniforms[j]] = gl.getUniformLocation(p, uniforms[j]);
  prog.use = function () { gl.useProgram(p); };
  return prog;
};

GL.texture = function (source, opts) {
  opts = opts || {};
  var gl = GL.gl;
  var t = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, t);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, source);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.NEAREST);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.NEAREST);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  return t;
};

// bind interleaved float attribs: layout [[name, size], ...] with stride = sum*4
GL.bindMesh = function (prog, vbo, layout, ibo) {
  var gl = GL.gl;
  gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
  var stride = 0;
  for (var i = 0; i < layout.length; i++) stride += layout[i][1] * 4;
  var off = 0;
  for (var k = 0; k < layout.length; k++) {
    var loc = prog.a[layout[k][0]];
    if (loc >= 0 && loc !== null && loc !== undefined) {
      gl.enableVertexAttribArray(loc);
      gl.vertexAttribPointer(loc, layout[k][1], gl.FLOAT, false, stride, off);
    }
    off += layout[k][1] * 4;
  }
  if (ibo) gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
};

// ---------------- shaders ----------------
var SHADERS = {};

SHADERS.chunkFS = [
  'precision mediump float;',
  'uniform sampler2D uTex;',
  'uniform float uSun;',
  'uniform float uMinL;',
  'uniform float uAlpha;',
  'uniform float uCutoff;',
  'uniform vec3 uFogCol;',
  'varying vec2 vUV;',
  'varying vec2 vLight;',
  'varying float vFog;',
  'void main(){',
  '  vec4 tex = texture2D(uTex, vUV);',
  '  if (tex.a < uCutoff) discard;',
  '  float light = max(vLight.y, vLight.x * uSun);',
  '  light = max(light, uMinL);',
  '  vec3 col = tex.rgb * light;',
  '  col = mix(col, uFogCol, vFog);',
  '  gl_FragColor = vec4(col, tex.a * uAlpha);',
  '}'
].join('\n');

SHADERS.chunkVS = [
  'attribute vec3 aPos;',
  'attribute vec2 aUV;',
  'attribute vec2 aLight;',
  'uniform mat4 uPV;',
  'uniform vec3 uCam;',
  'uniform float uFogNear, uFogFar;',
  'varying vec2 vUV;',
  'varying vec2 vLight;',
  'varying float vFog;',
  'void main(){',
  '  gl_Position = uPV * vec4(aPos, 1.0);',
  '  vUV = aUV;',
  '  vLight = aLight;',
  '  float d = distance(aPos, uCam);',
  '  vFog = clamp((d - uFogNear) / (uFogFar - uFogNear), 0.0, 1.0);',
  '  vFog = vFog * vFog;',
  '}'
].join('\n');

// entity/model shader (per-part model matrix, uniform light)
SHADERS.entVS = [
  'attribute vec3 aPos;',
  'attribute vec2 aUV;',
  'attribute vec4 aCol;', // rgb tint * faceShade, a unused
  'uniform mat4 uPV;',
  'uniform mat4 uM;',
  'uniform vec3 uCam;',
  'uniform float uFogNear, uFogFar;',
  'varying vec2 vUV;',
  'varying vec4 vCol;',
  'varying float vFog;',
  'void main(){',
  '  vec4 wp = uM * vec4(aPos, 1.0);',
  '  gl_Position = uPV * wp;',
  '  vUV = aUV;',
  '  vCol = aCol;',
  '  float d = distance(wp.xyz, uCam);',
  '  vFog = clamp((d - uFogNear) / (uFogFar - uFogNear), 0.0, 1.0);',
  '  vFog = vFog * vFog;',
  '}'
].join('\n');

SHADERS.entFS = [
  'precision mediump float;',
  'uniform sampler2D uTex;',
  'uniform float uLight;',
  'uniform float uAlpha;',
  'uniform vec4 uTint;',
  'uniform vec3 uFogCol;',
  'varying vec2 vUV;',
  'varying vec4 vCol;',
  'varying float vFog;',
  'void main(){',
  '  vec4 tex = texture2D(uTex, vUV);',
  '  if (tex.a < 0.5) discard;',
  '  vec3 col = tex.rgb * vCol.rgb * uTint.rgb * uLight;',
  '  col = mix(col, uFogCol, vFog);',
  '  gl_FragColor = vec4(col, uAlpha);',
  '}'
].join('\n');

// flat color lines (selection box)
SHADERS.lineVS = [
  'attribute vec3 aPos;',
  'uniform mat4 uPV;',
  'void main(){ gl_Position = uPV * vec4(aPos, 1.0); }'
].join('\n');
SHADERS.lineFS = [
  'precision mediump float;',
  'uniform vec4 uColor;',
  'void main(){ gl_FragColor = uColor; }'
].join('\n');

// sky gradient fullscreen quad
SHADERS.skyVS = [
  'attribute vec2 aPos;', // ndc
  'uniform vec3 uFwd, uRight, uUp;',
  'uniform float uTanF, uAspect;',
  'varying vec3 vDir;',
  'void main(){',
  '  gl_Position = vec4(aPos, 0.9999, 1.0);',
  '  vDir = normalize(uFwd + aPos.x * uTanF * uAspect * uRight + aPos.y * uTanF * uUp);',
  '}'
].join('\n');
SHADERS.skyFS = [
  'precision mediump float;',
  'uniform vec3 uTop, uMid, uBot;',
  'uniform float uRain;',
  'varying vec3 vDir;',
  'void main(){',
  '  float h = vDir.y;',
  '  vec3 col;',
  '  if (h > 0.0) col = mix(uMid, uTop, pow(h, 0.6));',
  '  else col = mix(uMid, uBot, pow(-h, 0.5));',
  '  col = mix(col, col * 0.55, uRain);',
  '  gl_FragColor = vec4(col, 1.0);',
  '}'
].join('\n');

// stars / points
SHADERS.starVS = [
  'attribute vec3 aPos;',
  'uniform mat4 uPV;',
  'uniform float uSize;',
  'void main(){',
  '  gl_Position = uPV * vec4(aPos, 1.0);',
  '  gl_PointSize = uSize;',
  '}'
].join('\n');
SHADERS.starFS = [
  'precision mediump float;',
  'uniform float uAlpha;',
  'void main(){ gl_FragColor = vec4(1.0, 1.0, 0.95, uAlpha); }'
].join('\n');

window.m4ident = m4ident; window.m4mul = m4mul; window.m4persp = m4persp;
window.m4translate = m4translate; window.m4rotX = m4rotX; window.m4rotY = m4rotY;
window.m4rotZ = m4rotZ; window.m4scale = m4scale; window.m4chain = m4chain;
window.m4view = m4view; window.GL = GL; window.SHADERS = SHADERS;

</script>
<script>
// ============================================================
// mesher.js — chunk meshing: cubes with ambient occlusion,
// cutouts, liquids, and special shapes (torch/ladder/door/
// bed/stairs/slab/fence/chest/crops/cake/fire/sign/...)
// ============================================================
'use strict';

var Mesher = { meshes: {} };

function occludes(id) {
  if (id === B.AIR) return false;
  var d = BD[id];
  return d.opaque || (d.cutout && !d.cross && !d.special);
}

var AO_F = [0.42, 0.62, 0.8, 1.0];
var FACE_SHADE = { py: 1.0, ny: 0.55, px: 0.72, nx: 0.72, pz: 0.84, nz: 0.84 };

// face defs: verts [BL, BR, TR, TL] seen from outside the face
var FACES = [
  { key: 'px', n: [1, 0, 0], v: [[1, 0, 1], [1, 0, 0], [1, 1, 0], [1, 1, 1]] },
  { key: 'nx', n: [-1, 0, 0], v: [[0, 0, 0], [0, 0, 1], [0, 1, 1], [0, 1, 0]] },
  { key: 'py', n: [0, 1, 0], v: [[0, 1, 1], [1, 1, 1], [1, 1, 0], [0, 1, 0]] },
  { key: 'ny', n: [0, -1, 0], v: [[0, 0, 0], [1, 0, 0], [1, 0, 1], [0, 0, 1]] },
  { key: 'pz', n: [0, 0, 1], v: [[0, 0, 1], [1, 0, 1], [1, 1, 1], [0, 1, 1]] },
  { key: 'nz', n: [0, 0, -1], v: [[1, 0, 0], [0, 0, 0], [0, 1, 0], [1, 1, 0]] }
];
var FACE_FRONT = { 0: 'pz', 1: 'nx', 2: 'nz', 3: 'px' };

function grassTiles(biome) {
  if (biome === 3 || biome === 7) return { top: 'grass_top_forest', side: 'grass_side_forest' };
  if (biome === 8) return { top: 'grass_top_jungle', side: 'grass_side_jungle' };
  return { top: 'grass_top_plains', side: 'grass_side_plains' };
}

Mesher.build = function (world, cx, cz) {
  var gl = GL.gl;
  var key = cx + ',' + cz;
  this.drop(key);
  var x0 = cx * 16, z0 = cz * 16;

  // neighborhood light accessor (3x3 chunks)
  var nL = {};
  for (var dxx = -1; dxx <= 1; dxx++) for (var dzz = -1; dzz <= 1; dzz++) {
    nL[(cx + dxx) + ',' + (cz + dzz)] = world.lightChunk(cx + dxx, cz + dzz);
  }
  function skyAt(x, y, z) {
    if (y >= 128) return 15;
    if (y < 0) return 0;
    var L = nL[(x >> 4) + ',' + (z >> 4)];
    if (!L) return 15;
    return L.sky[((x & 15) * 16 + (z & 15)) * 128 + y];
  }
  function blkAt(x, y, z) {
    if (y >= 128 || y < 0) return 0;
    var L = nL[(x >> 4) + ',' + (z >> 4)];
    if (!L) return 0;
    return L.blk[((x & 15) * 16 + (z & 15)) * 128 + y];
  }
  var blockAt = function (x, y, z) { return world.get(x, y, z); };

  // ---- two accumulators: solid + water ----
  var acc = {
    solid: { arr: [], ind: [], nv: 0 },
    water: { arr: [], ind: [], nv: 0 }
  };
  var out = { solid: [], water: [] };
  function flush(target) {
    var a = acc[target];
    if (!a.ind.length) return;
    var vbo = gl.createBuffer(), ibo = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(a.arr), gl.STATIC_DRAW);
    gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
    gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, GL.uint32 ? new Uint32Array(a.ind) : new Uint16Array(a.ind), gl.STATIC_DRAW);
    out[target].push({ vbo: vbo, ibo: ibo, n: a.ind.length, i32: GL.uint32 });
    a.arr = []; a.ind = []; a.nv = 0;
  }
  // emit quad: 4 corners, uv rect, per-corner light pairs, flip, target pass
  function quad(vs, uvr, ls, flip, target) {
    var a = acc[target || 'solid'];
    if (a.nv > 65500) flush(target || 'solid');
    var base = a.nv;
    var uvq = [[uvr[0], uvr[3]], [uvr[2], uvr[3]], [uvr[2], uvr[1]], [uvr[0], uvr[1]]];
    for (var i = 0; i < 4; i++) {
      a.arr.push(vs[i][0], vs[i][1], vs[i][2], uvq[i][0], uvq[i][1], ls[i][0], ls[i][1]);
    }
    if (flip) a.ind.push(base + 1, base + 2, base + 3, base + 1, base + 3, base);
    else a.ind.push(base, base + 1, base + 2, base, base + 2, base + 3);
    a.nv += 4;
  }
  function lightAt4(x, y, z, shade, aoArr) {
    var s = skyAt(x, y, z) / 15, b = blkAt(x, y, z) / 15;
    var r = [];
    for (var i = 0; i < 4; i++) {
      var m = shade * (aoArr ? AO_F[aoArr[i]] : 1);
      r.push([s * m, b * m]);
    }
    return r;
  }
  function subUV(t, px0, py0, px1, py1) {
    var u0 = t[0] + (t[2] - t[0]) * px0 / 16, v0 = t[1] + (t[3] - t[1]) * py0 / 16;
    var u1 = t[0] + (t[2] - t[0]) * px1 / 16, v1 = t[1] + (t[3] - t[1]) * py1 / 16;
    return [u0, v0, u1, v1];
  }
  function texOf(def, faceKey, frontFace) {
    var t = def.tex;
    if (t.all) return t.all;
    if (faceKey === 'py') return t.top || t.side;
    if (faceKey === 'ny') return t.bot || t.side;
    if (frontFace && faceKey === frontFace) return t.front || t.side;
    return t.side;
  }
  function faceAO(x, y, z, f, corner) {
    var n = f.n;
    var nx = x + n[0], ny = y + n[1], nz = z + n[2];
    var dx = 0, dy = 0, dz = 0;
    if (n[0] === 0) dx = corner[0] ? 1 : -1;
    if (n[1] === 0) dy = corner[1] ? 1 : -1;
    if (n[2] === 0) dz = corner[2] ? 1 : -1;
    var s1, s2, cx2, cy2, cz2;
    if (n[0] !== 0) {
      s1 = occludes(blockAt(nx, ny + dy, nz)) ? 1 : 0;
      s2 = occludes(blockAt(nx, ny, nz + dz)) ? 1 : 0;
      cx2 = nx; cy2 = ny + dy; cz2 = nz + dz;
    } else if (n[1] !== 0) {
      s1 = occludes(blockAt(nx + dx, ny, nz)) ? 1 : 0;
      s2 = occludes(blockAt(nx, ny, nz + dz)) ? 1 : 0;
      cx2 = nx + dx; cy2 = ny; cz2 = nz + dz;
    } else {
      s1 = occludes(blockAt(nx + dx, ny, nz)) ? 1 : 0;
      s2 = occludes(blockAt(nx, ny + dy, nz)) ? 1 : 0;
      cx2 = nx + dx; cy2 = ny + dy; cz2 = nz;
    }
    var c = occludes(blockAt(cx2, cy2, cz2)) ? 1 : 0;
    if (s1 && s2) return 0;
    return 3 - (s1 + s2 + c);
  }
  // one face of an arbitrary box; light sampled from the adjacent cell
  function boxFace(x, y, z, min, max, f, uvr, opt) {
    opt = opt || {};
    var a = opt.noAO ? null : [0, 0, 0, 0];
    var vs = [];
    for (var i = 0; i < 4; i++) {
      var v = f.v[i];
      vs.push([x + (v[0] ? max[0] : min[0]), y + (v[1] ? max[1] : min[1]), z + (v[2] ? max[2] : min[2])]);
      if (a) a[i] = faceAO(x, y, z, f, v);
    }
    var ls = lightAt4(x + f.n[0], y + f.n[1], z + f.n[2], FACE_SHADE[f.key] * (opt.shadeMul || 1), a);
    quad(vs, uvr, ls, a ? (a[0] + a[2] > a[1] + a[3]) : false, opt.water ? 'water' : 'solid');
  }
  // emit box with per-face tile or explicit uv rects
  function emitBox(x, y, z, min, max, opt) {
    opt = opt || {};
    var tiles = opt.tiles || {};
    for (var fi = 0; fi < 6; fi++) {
      var f = FACES[fi];
      if (opt.skip && opt.skip[f.key]) continue;
      var uvr;
      if (opt.uv && opt.uv[f.key]) {
        uvr = opt.uv[f.key];
      } else {
        var tileName = tiles[f.key] || tiles.all;
        if (!tileName) continue;
        var t = Tex.uv(tileName);
        var su0 = 0, sv0 = 0, su1 = 16, sv1 = 16;
        if (f.key === 'px' || f.key === 'nx') { su0 = min[2] * 16; su1 = max[2] * 16; sv0 = (1 - max[1]) * 16; sv1 = (1 - min[1]) * 16; }
        else if (f.key === 'pz' || f.key === 'nz') { su0 = min[0] * 16; su1 = max[0] * 16; sv0 = (1 - max[1]) * 16; sv1 = (1 - min[1]) * 16; }
        else { su0 = min[0] * 16; su1 = max[0] * 16; sv0 = min[2] * 16; sv1 = max[2] * 16; }
        uvr = subUV(t, su0, sv0, su1, sv1);
      }
      boxFace(x, y, z, min, max, f, uvr, { noAO: opt.noAO, water: opt.water, shadeMul: opt.shadeMul });
    }
  }
  function emitCross(x, y, z, tileName, bright) {
    var t = Tex.uv(tileName);
    var l = bright ? [[1, 1], [1, 1], [1, 1], [1, 1]] : lightAt4(x, y, z, 1.0, null);
    var s = 0.92, o = (1 - s) / 2, a = o, b = o + s;
    var q1 = [[x + a, y, z + a], [x + b, y, z + b], [x + b, y + 1, z + b], [x + a, y + 1, z + a]];
    var q2 = [[x + b, y, z + a], [x + a, y, z + b], [x + a, y + 1, z + b], [x + b, y + 1, z + a]];
    quad(q1, t, l, false); quad([q1[1], q1[0], q1[3], q1[2]], t, l, false);
    quad(q2, t, l, false); quad([q2[1], q2[0], q2[3], q2[2]], t, l, false);
  }

  var blocks = world.blocks, SZ = world.size;
  for (var lx = 0; lx < 16; lx++) for (var lz = 0; lz < 16; lz++) {
    var wx = x0 + lx, wz = z0 + lz;
    var colBase = (wx * SZ + wz) * 128;
    var biome = world.biome[wx * SZ + wz];
    for (var y = 0; y < 128; y++) {
      var id = blocks[colBase + y];
      if (id === 0) continue;
      var def = BD[id];
      var meta = world.meta[wx + ',' + y + ',' + wz];
      var fac = meta ? (meta.f !== undefined ? meta.f : 0) : 0;

      // ---------- liquids ----------
      if (def.liquid) {
        var above = blockAt(wx, y + 1, wz);
        var topH = (above === id) ? 1 : 0.875;
        var tl = lightAt4(wx, y, wz, 1.0, null);
        var lq = id === B.WATER ? 'water' : 'lava';
        if (above !== id && !BD[above].opaque) {
          quad([[wx, y + topH, wz + 1], [wx + 1, y + topH, wz + 1], [wx + 1, y + topH, wz], [wx, y + topH, wz]], Tex.uv(lq), tl, false, 'water');
        }
        for (var sd = 0; sd < 4; sd++) {
          var sdx = sd === 0 ? 1 : sd === 1 ? -1 : 0, sdz = sd === 2 ? 1 : sd === 3 ? -1 : 0;
          var nid2 = blockAt(wx + sdx, y, wz + sdz);
          if (nid2 === id || BD[nid2].opaque) continue;
          var sf = FACES[sd === 0 ? 0 : sd === 1 ? 1 : sd === 2 ? 4 : 5];
          var vs2 = [];
          for (var vi = 0; vi < 4; vi++) {
            var vv = sf.v[vi];
            vs2.push([wx + (vv[0] ? (sdx > 0 ? 0.999 : 1) : (sdx < 0 ? 0.001 : 0)),
            y + (vv[1] ? topH : 0),
            wz + (vv[2] ? (sdz > 0 ? 0.999 : 1) : (sdz < 0 ? 0.001 : 0))]);
            if (vv[0] && sdx === 0) vs2[vi][0] = wx + 1;
            if (!vv[0] && sdx === 0) vs2[vi][0] = wx;
            if (vv[2] && sdz === 0) vs2[vi][2] = wz + 1;
            if (!vv[2] && sdz === 0) vs2[vi][2] = wz;
          }
          quad(vs2, Tex.uv(lq), tl, false, 'water');
        }
        var below = blockAt(wx, y - 1, wz);
        if (below !== id && !BD[below].opaque) {
          quad([[wx, y + 0.002, wz], [wx + 1, y + 0.002, wz], [wx + 1, y + 0.002, wz + 1], [wx, y + 0.002, wz + 1]], Tex.uv(lq), tl, false, 'water');
        }
        continue;
      }

      // ---------- cross plants ----------
      if (def.cross) {
        var tName = def.tex.all;
        if (id === B.WHEAT) tName = 'wheat_' + ((meta && meta.stage) || 0);
        emitCross(wx, y, wz, tName, false);
        continue;
      }

      // ---------- special shapes ----------
      if (def.special) {
        switch (def.special) {
          case 'torch': {
            var torchTile = id === B.RS_TORCH ? 'rs_torch' : 'torch';
            var ox = 0, oz = 0, yb = 0;
            if (meta && meta.wall !== undefined) {
              // wall: 0=north(-Z) face of block -> torch leans from +Z side
              if (meta.wall === 0) { oz = -0.28; yb = 0.22; }
              else if (meta.wall === 2) { oz = 0.28; yb = 0.22; }
              else if (meta.wall === 1) { ox = -0.28; yb = 0.22; }
              else if (meta.wall === 3) { ox = 0.28; yb = 0.22; }
            }
            var tt = Tex.uv(torchTile);
            var sideUV = subUV(tt, 7, 6, 9, 16), capUV = subUV(tt, 7, 4, 9, 6);
            emitBox(wx, y, wz, [7 / 16 + ox, yb, 7 / 16 + oz], [9 / 16 + ox, yb + 10 / 16, 9 / 16 + oz], {
              uv: { px: sideUV, nx: sideUV, pz: sideUV, nz: sideUV, py: capUV, ny: capUV }
            }, { noAO: true });
            break;
          }
          case 'ladder': {
            var lt = Tex.uv('ladder'), lo = 0.06;
            var lv;
            // fac = direction toward the supporting wall
            if (fac === 0) lv = [[wx + 1, y, wz + 1 - lo], [wx, y, wz + 1 - lo], [wx, y + 1, wz + 1 - lo], [wx + 1, y + 1, wz + 1 - lo]];
            else if (fac === 2) lv = [[wx, y, wz + lo], [wx + 1, y, wz + lo], [wx + 1, y + 1, wz + lo], [wx, y + 1, wz + lo]];
            else if (fac === 1) lv = [[wx + lo, y, wz + 1], [wx + lo, y, wz], [wx + lo, y + 1, wz], [wx + lo, y + 1, wz + 1]];
            else lv = [[wx + 1 - lo, y, wz], [wx + 1 - lo, y, wz + 1], [wx + 1 - lo, y + 1, wz + 1], [wx + 1 - lo, y + 1, wz]];
            var ll = lightAt4(wx, y, wz, 1, null);
            quad(lv, lt, ll, false); quad([lv[1], lv[0], lv[3], lv[2]], lt, ll, false);
            break;
          }
          case 'fence': {
            var pt = def.tex.all;
            emitBox(wx, y, wz, [6 / 16, 0, 6 / 16], [10 / 16, 1, 10 / 16], { tiles: { all: pt } }, {});
            var dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]];
            for (var dd = 0; dd < 4; dd++) {
              var nid3 = blockAt(wx + dirs[dd][0], y, wz + dirs[dd][1]);
              if (!(nid3 === id || BD[nid3].opaque)) continue;
              var rx0, rx1, rz0, rz1;
              if (dirs[dd][0] === 1) { rx0 = 10 / 16; rx1 = 1; rz0 = 6 / 16; rz1 = 10 / 16; }
              else if (dirs[dd][0] === -1) { rx0 = 0; rx1 = 6 / 16; rz0 = 6 / 16; rz1 = 10 / 16; }
              else if (dirs[dd][1] === 1) { rx0 = 6 / 16; rx1 = 10 / 16; rz0 = 10 / 16; rz1 = 1; }
              else { rx0 = 6 / 16; rx1 = 10 / 16; rz0 = 0; rz1 = 6 / 16; }
              emitBox(wx, y, wz, [rx0, 6 / 16, rz0], [rx1, 9 / 16, rz1], { tiles: { all: pt } }, {});
              emitBox(wx, y, wz, [rx0, 12 / 16, rz0], [rx1, 15 / 16, rz1], { tiles: { all: pt } }, {});
            }
            break;
          }
          case 'door': {
            var dt = Tex.uv(id === B.DOOR_U ? 'door_upper' : 'door_lower');
            var open = meta && meta.open;
            var th = 3 / 16, dmin, dmax;
            if (open) {
              if (fac % 2 === 0) { dmin = [0, 0, 0]; dmax = [th, 1, 1]; }
              else { dmin = [0, 0, 0]; dmax = [1, 1, th]; }
            } else {
              if (fac === 0) { dmin = [0, 0, 0]; dmax = [1, 1, th]; }
              else if (fac === 2) { dmin = [0, 0, 1 - th]; dmax = [1, 1, 1]; }
              else if (fac === 1) { dmin = [1 - th, 0, 0]; dmax = [1, 1, 1]; }
              else { dmin = [0, 0, 0]; dmax = [th, 1, 1]; }
            }
            emitBox(wx, y, wz, dmin, dmax, {
              uv: { px: dt, nx: dt, pz: dt, nz: dt }, skip: { py: true, ny: true }
            }, {});
            break;
          }
          case 'bed': {
            var isHead = id === B.BED_HEAD;
            var bt2 = Tex.uv(isHead ? 'bed_top_head' : 'bed_top_foot');
            var bs = Tex.uv('bed_side'), bp = Tex.uv('planks');
            emitBox(wx, y, wz, [0, 0, 0], [1, 9 / 16, 1], {
              uv: { py: bt2, px: bs, nx: bs, pz: bs, nz: bs, ny: bp }
            }, {});
            break;
          }
          case 'stairs': {
            var sb = def.tex.all;
            emitBox(wx, y, wz, [0, 0, 0], [1, 0.5, 1], { tiles: { all: sb } }, {});
            var hi;
            if (fac === 0) hi = [0, 0.5, 0.5, 1, 1, 1];
            else if (fac === 1) hi = [0, 0.5, 0, 0.5, 1, 1];
            else if (fac === 2) hi = [0, 0.5, 0, 1, 1, 0.5];
            else hi = [0.5, 0.5, 0, 1, 1, 1];
            emitBox(wx, y, wz, [hi[0], hi[1], hi[2]], [hi[3], hi[4], hi[5]], { tiles: { all: sb } }, {});
            break;
          }
          case 'sign': {
            emitBox(wx, y, wz, [7 / 16, 0, 7 / 16], [9 / 16, 10 / 16, 9 / 16], { tiles: { all: 'planks' } }, { noAO: true });
            var st = Tex.uv('planks');
            var sl = lightAt4(wx, y, wz, 1, null);
            var sy = y + 10 / 16;
            quad([[wx + 1 / 16, sy, wz + 7 / 16], [wx + 15 / 16, sy, wz + 7 / 16], [wx + 15 / 16, sy + 6 / 16, wz + 7 / 16], [wx + 1 / 16, sy + 6 / 16, wz + 7 / 16]], st, sl, false);
            quad([[wx + 15 / 16, sy, wz + 7 / 16], [wx + 1 / 16, sy, wz + 7 / 16], [wx + 1 / 16, sy + 6 / 16, wz + 7 / 16], [wx + 15 / 16, sy + 6 / 16, wz + 7 / 16]], st, sl, false);
            break;
          }
          case 'fire': {
            emitCross(wx, y, wz, ((wx + y + wz) & 1) ? 'fire_0' : 'fire_1', true);
            break;
          }
          case 'lever': {
            emitBox(wx, y, wz, [4 / 16, 0, 5 / 16], [12 / 16, 2 / 16, 11 / 16], { tiles: { all: 'cobble' } }, { noAO: true });
            emitBox(wx, y, wz, [7 / 16, 2 / 16, 7.4 / 16], [9 / 16, 10 / 16, 8.6 / 16], { tiles: { all: 'planks' } }, { noAO: true });
            break;
          }
          case 'plate': {
            emitBox(wx, y, wz, [3 / 16, 0, 3 / 16], [13 / 16, 1 / 16, 13 / 16], { tiles: { all: 'planks' } }, { noAO: true });
            break;
          }
          case 'cake': {
            var eaten = meta && meta.eaten ? meta.eaten : 0;
            var ct = Tex.uv('cake_top'), cs = Tex.uv('cake_side');
            emitBox(wx, y, wz, [1 / 16 + eaten * 2.3 / 16, 0, 2 / 16], [15 / 16, 7 / 16, 14 / 16], {
              uv: { py: ct, ny: cs, px: cs, nx: cs, pz: cs, nz: cs }
            }, {});
            break;
          }
        }
        continue;
      }

      // ---------- slabs ----------
      if (def.slab) {
        emitBox(wx, y, wz, [0, 0, 0], [1, 0.5, 1], { tiles: { all: def.tex.all } }, {});
        continue;
      }

      // ---------- custom boxes (chest / furnace front / cactus / farmland) ----------
      if (def.boxes) {
        var bx = def.boxes[0];
        var frontFace = def.tex.front ? FACE_FRONT[fac] : null;
        var tuv = {};
        var faces6 = ['py', 'ny', 'px', 'nx', 'pz', 'nz'];
        for (var tf = 0; tf < 6; tf++) {
          tuv[faces6[tf]] = Tex.uv(texOf(def, faces6[tf], frontFace));
        }
        if (id === B.FARMLAND) {
          tuv.py = Tex.uv(meta && meta.wet ? 'farmland_wet' : 'farmland_dry');
          tuv.px = tuv.nx = tuv.pz = tuv.nz = tuv.ny = Tex.uv('dirt');
        }
        if (id === B.CHEST || id === B.FURNACE || id === B.FURNACE_LIT) {
          // container look: force front tile on the facing side
          if (def.tex.front) tuv[FACE_FRONT[fac]] = Tex.uv(def.tex.front);
        }
        var minB = [bx[0] / 16, bx[1] / 16, bx[2] / 16], maxB = [bx[3] / 16, bx[4] / 16, bx[5] / 16];
        if (id === B.FARMLAND) maxB[1] = 15 / 16;
        emitBox(wx, y, wz, minB, maxB, { uv: tuv }, {});
        continue;
      }

      // ---------- full cube ----------
      var isCutout = def.cutout;
      for (var fi2 = 0; fi2 < 6; fi2++) {
        var fc = FACES[fi2];
        var nx4 = wx + fc.n[0], ny4 = y + fc.n[1], nz4 = wz + fc.n[2];
        var nid4 = blockAt(nx4, ny4, nz4);
        if (BD[nid4].opaque) continue;
        if (isCutout && nid4 === id) continue;
        var tileName2;
        if (id === B.GRASS) {
          var gt = grassTiles(biome);
          tileName2 = fc.key === 'py' ? gt.top : (fc.key === 'ny' ? 'dirt' : gt.side);
        } else {
          tileName2 = texOf(def, fc.key, def.tex.front ? FACE_FRONT[fac] : null);
        }
        var t4 = Tex.uv(tileName2);
        var ao4 = [0, 0, 0, 0], vs5 = [];
        for (var i5 = 0; i5 < 4; i5++) {
          var v5 = fc.v[i5];
          vs5.push([wx + v5[0], y + v5[1], wz + v5[2]]);
          ao4[i5] = faceAO(wx, y, wz, fc, v5);
        }
        var ls5 = lightAt4(nx4, ny4, nz4, FACE_SHADE[fc.key], ao4);
        quad(vs5, t4, ls5, ao4[0] + ao4[2] > ao4[1] + ao4[3]);
      }
    }
  }
  flush('solid'); flush('water');
  this.meshes[key] = out;
  return out;
};

Mesher.drop = function (key) {
  var m = this.meshes[key];
  if (!m) return;
  var gl = GL.gl;
  for (var p = 0; p < m.solid.length; p++) { gl.deleteBuffer(m.solid[p].vbo); gl.deleteBuffer(m.solid[p].ibo); }
  for (var w = 0; w < m.water.length; w++) { gl.deleteBuffer(m.water[w].vbo); gl.deleteBuffer(m.water[w].ibo); }
  delete this.meshes[key];
};

window.Mesher = Mesher;

</script>
<script>
// ============================================================
// render.js — WebGL renderer: sky/sun/moon/stars/clouds,
// chunk drawing, entity models (procedural skins), particles,
// item drops, held-item view model, block overlay, weather
// ============================================================
'use strict';

var R = {
  W: 1280, H: 720, fov: 70 * Math.PI / 180,
  progChunk: null, progEnt: null, progLine: null, progSky: null, progStar: null,
  atlasTex: null, entTex: null,
  fsQuad: null,
  starBuf: null, starCount: 0, stars: [],
  cloudMesh: null,
  dyn: { arr: null, n: 0, buf: null },      // billboard quads
  lineArr: null, lineN: 0, lineBuf: null,
  partMeshCache: {}, blockDropCache: {},
  renderDist: 7,
  meshQueue: [],
  drawStats: { chunks: 0, tris: 0 }
};

// ================= entity atlas (procedural skins) =================
var ENT = { canvas: null, ctx: null, tex: null, idx: {}, _n: 0 };

function entClaim(name) {
  var i = ENT._n++;
  var x = (i % 16) * 16, y = ((i / 16) | 0) * 16;
  ENT.idx[name] = [x, y];
  return [x, y];
}
function entNoise(x, y, w, h, cols, seedStr) {
  var rnd = mulberry32(strSeed(seedStr || (x + '_' + y)));
  var c = ENT.ctx;
  for (var yy = 0; yy < h; yy++) for (var xx = 0; xx < w; xx++) {
    c.fillStyle = cols[(rnd() * cols.length) | 0];
    c.fillRect(x + xx, y + yy, 1, 1);
  }
}
function entRect(x, y, w, h, col) { ENT.ctx.fillStyle = col; ENT.ctx.fillRect(x, y, w, h); }

// paint a full mob tile-set; regions drawn small (face areas)
function paintMobTiles(prefix, spec) {
  // head front (region 8x8 with eyes/mouth)
  var hf = entClaim(prefix + '_hf');
  entNoise(hf[0], hf[1], 8, 8, spec.skin, prefix + 'hf');
  if (spec.eyes) {
    entRect(hf[0] + 1, hf[1] + 2, 2, 2, spec.eyes);
    entRect(hf[0] + 5, hf[1] + 2, 2, 2, spec.eyes);
    if (spec.eyeDot) { entRect(hf[0] + 1, hf[1] + 2, 1, 1, spec.eyeDot); entRect(hf[0] + 5, hf[1] + 2, 1, 1, spec.eyeDot); }
  }
  if (spec.mouth) entRect(hf[0] + 3, hf[1] + 5, 2, 2, spec.mouth);
  if (spec.creeperFace) {
    entRect(hf[0] + 1, hf[1] + 1, 2, 2, '#111');
    entRect(hf[0] + 5, hf[1] + 1, 2, 2, '#111');
    entRect(hf[0] + 3, hf[1] + 3, 2, 3, '#111');
    entRect(hf[0] + 2, hf[1] + 4, 1, 3, '#111');
    entRect(hf[0] + 5, hf[1] + 4, 1, 3, '#111');
  }
  if (spec.beak) entRect(hf[0] + 3, hf[1] + 4, 2, 2, spec.beak);
  if (spec.snout) {
    entRect(hf[0] + 2, hf[1] + 4, 4, 3, spec.snout);
    entRect(hf[0] + 3, hf[1] + 5, 1, 1, '#7a4a48');
    entRect(hf[0] + 5, hf[1] + 5, 1, 1, '#7a4a48');
  }
  var hs = entClaim(prefix + '_hs'); entNoise(hs[0], hs[1], 8, 8, spec.skin, prefix + 'hs');
  var ht = entClaim(prefix + '_ht'); entNoise(ht[0], ht[1], 8, 8, spec.hair || spec.skin, prefix + 'ht');
  // body front: painted 12x12 so every sampled face size fits inside the tile
  var bf = entClaim(prefix + '_bf'); entNoise(bf[0], bf[1], 12, 12, spec.shirt, prefix + 'bf');
  if (spec.bodyStripe) entRect(bf[0] + 0, bf[1] + 4, 8, 2, spec.bodyStripe);
  var bs = entClaim(prefix + '_bs'); entNoise(bs[0], bs[1], 12, 12, spec.shirt, prefix + 'bs');
  // limbs: 12x12 (spider legs are 12px long, chicken wings 6px wide)
  var ar = entClaim(prefix + '_ar'); entNoise(ar[0], ar[1], 12, 12, spec.arm || spec.skin, prefix + 'ar');
  if (spec.sleeve) entRect(ar[0], ar[1], 4, 4, spec.sleeve);
  var lg = entClaim(prefix + '_lg'); entNoise(lg[0], lg[1], 12, 12, spec.pants || spec.skin, prefix + 'lg');
  // quadruped extras
  if (spec.quad) {
    var qh = entClaim(prefix + '_qh'); entNoise(qh[0], qh[1], 8, 8, spec.skin, prefix + 'qh');
    // body: 16x16 tile (cow/sheep bodies are 12 wide x 16 long — side faces sample 16px)
    var qb = entClaim(prefix + '_qb'); entNoise(qb[0], qb[1], 16, 16, spec.shirt, prefix + 'qb');
    if (spec.woolTrim) entRect(qb[0], qb[1], 12, 2, spec.woolTrim);
    if (spec.patches) { // white blotches like a classic cow hide
      var pr = mulberry32(strSeed(prefix + 'patch'));
      for (var pi = 0; pi < 5; pi++) {
        var pw = 3 + ((pr() * 4) | 0), ph = 3 + ((pr() * 4) | 0);
        entRect(qb[0] + ((pr() * (16 - pw)) | 0), qb[1] + ((pr() * (16 - ph)) | 0), pw, ph, '#e8e4dc');
      }
      entRect(qb[0] + 2, qb[1] + 2, 4, 3, spec.skin[0]);
    }
    var ql = entClaim(prefix + '_ql'); entNoise(ql[0], ql[1], 4, 12, spec.pants || spec.skin, prefix + 'ql');
  }
}

var PLAYER_SKINS = [
  { name: 'Blocky', skin: ['#c8946a', '#bd8760'], hair: '#4a3220', eyes: '#3a5f9e', shirt: ['#3aa0a0', '#339090'], pants: ['#5a5a8a', '#52527e'] },
  { name: 'Ranger', skin: ['#c8946a', '#bd8760'], hair: '#2a2a2a', eyes: '#2a5f2e', shirt: ['#5a8a3a', '#527e34'], pants: ['#4a3a2a', '#423426'] },
  { name: 'Ember', skin: ['#e0b088', '#d4a47c'], hair: '#a03a1a', eyes: '#7a2a1a', shirt: ['#c46a2a', '#b45f24'], pants: ['#3a3a3a', '#343434'] },
  { name: 'Frost', skin: ['#e8d8c8', '#dccbb8'], hair: '#d8d8e8', eyes: '#5a8ac4', shirt: ['#8ab4d8', '#7ea6c8'], pants: ['#4a5a7a', '#42526e'] },
  { name: 'Shadow', skin: ['#8a7a6a', '#7e6f60'], hair: '#111', eyes: '#c42222', shirt: ['#2a2a2a', '#242424'], pants: ['#1a1a1a', '#161616'] },
  { name: 'Gold', skin: ['#c8946a', '#bd8760'], hair: '#e8c83a', eyes: '#a88a1a', shirt: ['#e8c83a', '#d4b430'], pants: ['#7a6a2a', '#6e6026'] },
  { name: 'Rose', skin: ['#e0b8a0', '#d4ac94'], hair: '#d84a6a', eyes: '#9e3a5f', shirt: ['#d86a8a', '#c85f7e'], pants: ['#6a4a5a', '#5e4250'] },
  { name: 'Sage', skin: ['#b8a488', '#ac987c'], hair: '#6a8a5a', eyes: '#3a6a2a', shirt: ['#8aaa6a', '#7c9c60'], pants: ['#5a6a4a', '#505e42'] }
];

function buildEntityAtlas() {
  ENT.canvas = document.createElement('canvas');
  ENT.canvas.width = 256; ENT.canvas.height = 256;
  ENT.ctx = ENT.canvas.getContext('2d');
  ENT.idx = {}; ENT._n = 0;
  paintMobTiles('zombie', {
    skin: ['#4a7a3a', '#427032', '#528442'], eyes: '#11131f', mouth: '#2a3a22',
    shirt: ['#3a6a8a', '#32607e'], pants: ['#3a3a5a', '#343452']
  });
  paintMobTiles('skel', {
    skin: ['#c9c9c1', '#bdbdb5', '#d4d4cc'], eyes: '#1e1e1e', mouth: '#8a8a82',
    shirt: ['#c9c9c1', '#bdbdb5'], pants: ['#c9c9c1', '#bdbdb5'], arm: ['#c9c9c1', '#bdbdb5']
  });
  paintMobTiles('creeper', {
    skin: ['#4fa142', '#468f3a', '#58ad4b', '#3f8534'], creeperFace: true,
    shirt: ['#4fa142', '#468f3a'], pants: ['#3f8534', '#387a2e']
  });
  paintMobTiles('spider', {
    skin: ['#2e2725', '#262020', '#362e2b'], eyes: '#c42222', eyeDot: '#e85454',
    shirt: ['#2e2725', '#262020'], pants: ['#262020', '#1e1a18']
  });
  paintMobTiles('cow', {
    skin: ['#5c4033', '#523a2e', '#644839'], eyes: '#1a1a1a',
    shirt: ['#5c4033', '#523a2e'], quad: true, patches: true, pants: ['#5c4033', '#523a2e']
  });
  paintMobTiles('pig', {
    skin: ['#eea3a2', '#e39695', '#f4adac'], eyes: '#1a1a1a', snout: '#d8837f',
    shirt: ['#eea3a2', '#e39695'], quad: true, pants: ['#eea3a2', '#e39695']
  });
  paintMobTiles('sheep', {
    skin: ['#d8c2a0', '#ccb696'], eyes: '#1a1a1a',
    shirt: ['#e9e9e9', '#e0e0e0', '#f2f2f2'], quad: true, woolTrim: '#cfcfcf', patches: true, pants: ['#d8c2a0', '#ccb696']
  });
  paintMobTiles('chicken', {
    skin: ['#e8e8e8', '#dedede'], eyes: '#1a1a1a', beak: '#e8a33a',
    shirt: ['#e8e8e8', '#dedede'], pants: ['#e8a33a', '#d8942e'], arm: ['#d8d8d8', '#cecece']
  });
  paintMobTiles('slime', { skin: ['#6ec45a', '#63b850'], eyes: '#2a5a1e', shirt: ['#6ec45a', '#63b850'], pants: ['#6ec45a', '#63b850'] });
  for (var s = 0; s < PLAYER_SKINS.length; s++) {
    var sk = PLAYER_SKINS[s];
    paintMobTiles('pl' + s, {
      skin: sk.skin, hair: sk.hair, eyes: sk.eyes, mouth: '#9a7a5e',
      shirt: sk.shirt, pants: sk.pants, sleeve: sk.shirt[0]
    });
  }
  ENT.tex = GL.texture(ENT.canvas);
}

// ================= part mesh builder =================
// tile map: {px,nx,py,ny,pz,nz} names in ENT.idx; box [w,h,d] px; pivot [px,py,pz] in box coords
function partMesh(prefix, box, piv, faceMap, extra) {
  var key = prefix + '|' + box.join(',') + '|' + (faceMap ? faceMap.f : '') + (extra && extra.flipTex ? 'F' : '');
  if (R.partMeshCache[key]) return R.partMeshCache[key];
  var verts = [], inds = [];
  var w = box[0], h = box[1], d = box[2];
  var px = -piv[0], py = -piv[1], pz = -piv[2]; // box min rel to pivot
  var S = 1 / 16;
  var faces = [
    { key: 'px', c: [[w, 0, d], [w, 0, 0], [w, h, 0], [w, h, d]], shade: 0.7 },
    { key: 'nx', c: [[0, 0, 0], [0, 0, d], [0, h, d], [0, h, 0]], shade: 0.7 },
    { key: 'py', c: [[0, h, d], [w, h, d], [w, h, 0], [0, h, 0]], shade: 1.0 },
    { key: 'ny', c: [[0, 0, 0], [w, 0, 0], [w, 0, d], [0, 0, d]], shade: 0.55 },
    { key: 'pz', c: [[0, 0, d], [w, 0, d], [w, h, d], [0, h, d]], shade: 0.86 },
    { key: 'nz', c: [[w, 0, 0], [0, 0, 0], [0, h, 0], [w, h, 0]], shade: 0.86 }
  ];
  for (var f = 0; f < faces.length; f++) {
    var fc = faces[f];
    var tname = faceMap ? (faceMap[fc.key] || faceMap.all) : (prefix + '_' + faceTileSuffix(fc.key));
    var xy = ENT.idx[tname];
    if (!xy) xy = ENT.idx['pl0_' + faceTileSuffix(fc.key)];
    if (!xy) continue;
    // sub-rect by face size
    var fw = (fc.key === 'px' || fc.key === 'nx') ? d : w;
    var fh = (fc.key === 'py' || fc.key === 'ny') ? d : h;
    var u0 = (xy[0] + 0.2) / 256, v0 = (xy[1] + 0.2) / 256;
    var u1 = (xy[0] + Math.min(fw, 16) - 0.2) / 256, v1 = (xy[1] + Math.min(fh, 16) - 0.2) / 256;
    var base = verts.length / 9;
    var uvq = [[u0, v1], [u1, v1], [u1, v0], [u0, v0]];
    for (var v = 0; v < 4; v++) {
      var c = fc.c[v];
      verts.push((px + c[0]) * S, (py + c[1]) * S, (pz + c[2]) * S, uvq[v][0], uvq[v][1], fc.shade, fc.shade, fc.shade, 1);
    }
    inds.push(base, base + 1, base + 2, base, base + 2, base + 3);
  }
  var gl = GL.gl;
  var vbo = gl.createBuffer(), ibo = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(verts), gl.STATIC_DRAW);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
  gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, GL.uint32 ? new Uint32Array(inds) : new Uint16Array(inds), gl.STATIC_DRAW);
  var m = { vbo: vbo, ibo: ibo, n: inds.length, i32: GL.uint32 };
  R.partMeshCache[key] = m;
  return m;
}
function faceTileSuffix(key) {
  if (key === 'py') return 'ht';
  if (key === 'pz') return 'hf';
  if (key === 'ny') return 'hs';
  return 'hs';
}

// ================= models =================
var MODELS = {};

function defHumanoid(prefix) {
  var f = function (tile) { return prefix + '_' + tile; };
  return {
    height: 1.8, eye: 1.62, parts: [
      { m: partMesh(prefix, [8, 8, 8], [4, 0, 4], { pz: f('hf'), py: f('ht'), all: f('hs') }), off: [0, 24, 0], look: true },
      { m: partMesh(prefix, [8, 12, 4], [4, 6, 2], { pz: f('bf'), all: f('bs') }), off: [0, 18, 0] },
      { m: partMesh(prefix, [4, 12, 4], [2, 10, 2], { all: f('ar') }), off: [-6, 22, 0], swing: 'armL' },
      { m: partMesh(prefix, [4, 12, 4], [2, 10, 2], { all: f('ar') }), off: [6, 22, 0], swing: 'armR' },
      { m: partMesh(prefix, [4, 12, 4], [2, 12, 2], { all: f('lg') }), off: [-2, 12, 0], swing: 'legL' },
      { m: partMesh(prefix, [4, 12, 4], [2, 12, 2], { all: f('lg') }), off: [2, 12, 0], swing: 'legR' }
    ]
  };
}
function defQuad(prefix, legH, bodyW, bodyH, bodyL, headY, extras) {
  var f = function (tile) { return prefix + '_' + tile; };
  var parts = [
    { m: partMesh(prefix, [bodyW, bodyH, Math.min(bodyL, 16)], [bodyW / 2, bodyH / 2, bodyL / 2], { py: f('qb'), ny: f('qb'), all: f('qb') }), off: [0, legH + bodyH / 2, 0] },
    { m: partMesh(prefix, [8, 8, 8], [4, 4, 8], { pz: f('hf'), py: f('ht'), all: f('qh') }), off: [0, headY, -(bodyL / 2 + 4)], look: true }
  ];
  var legs = extras && extras.legs ? extras.legs : [[-(bodyW / 2 - 2), 1], [bodyW / 2 - 2, 1], [-(bodyW / 2 - 2), -1], [bodyW / 2 - 2, -1]];
  for (var i = 0; i < legs.length; i++) {
    parts.push({
      m: partMesh(prefix, [4, legH, 4], [2, legH, 2], { all: f('ql') }),
      off: [legs[i][0], legH, legs[i][1] * (bodyL / 2 - 3)], swing: i % 2 === 0 ? 'legL' : 'legR'
    });
  }
  if (extras && extras.wings) {
    parts.push({ m: partMesh(prefix, [1, 4, 6], [0.5, 4, 3], { all: f('ar') }), off: [-(bodyW / 2), legH + bodyH - 4, 0], swing: 'wingL' });
    parts.push({ m: partMesh(prefix, [1, 4, 6], [0.5, 4, 3], { all: f('ar') }), off: [(bodyW / 2), legH + bodyH - 4, 0], swing: 'wingR' });
  }
  return { height: legH + bodyH + (extras && extras.headAbove ? 8 : 0), eye: legH + bodyH, parts: parts };
}

function buildModels() {
  MODELS.zombie = defHumanoid('zombie');
  MODELS.skeleton = defHumanoid('skel');
  MODELS.creeper = (function () {
    var f = function (t) { return 'creeper_' + t; };
    var parts = [
      { m: partMesh('creeper', [8, 8, 8], [4, 0, 4], { pz: f('hf'), py: f('ht'), all: f('hs') }), off: [0, 18, 0], look: true },
      { m: partMesh('creeper', [8, 12, 4], [4, 6, 2], { all: f('bs') }), off: [0, 12, 0] }
    ];
    var lp = [[-2, 1, -3], [2, 1, -3], [-2, 1, 3], [2, 1, 3]];
    for (var i = 0; i < 4; i++) {
      parts.push({ m: partMesh('creeper', [4, 6, 4], [2, 6, 2], { all: f('lg') }), off: [lp[i][0], 6, lp[i][2]], swing: i < 2 ? 'legL' : 'legR' });
    }
    return { height: 1.75, eye: 1.55, parts: parts };
  })();
  MODELS.spider = (function () {
    var f = function (t) { return 'spider_' + t; };
    var parts = [
      { m: partMesh('spider', [10, 8, 12], [5, 4, 6], { all: f('bs') }), off: [0, 6, 2] },
      { m: partMesh('spider', [8, 6, 8], [4, 3, 8], { pz: f('hf'), py: f('ht'), all: f('hs') }), off: [0, 6, -6], look: true }
    ];
    for (var i = 0; i < 8; i++) {
      var side = i % 2 === 0 ? -1 : 1;
      var seg = (i / 2) | 0;
      parts.push({
        m: partMesh('spider', [12, 2, 2], [0, 1, 1], { all: f('lg') }),
        off: [side * 5, 7, -4 + seg * 3], swing: i % 4 < 2 ? 'legL' : 'legR', tiltZ: side * -0.5
      });
    }
    return { height: 0.9, eye: 0.6, parts: parts, wide: true };
  })();
  MODELS.cow = defQuad('cow', 10, 12, 10, 18, 18, {});
  MODELS.pig = defQuad('pig', 6, 10, 8, 16, 10, {});
  MODELS.sheep = defQuad('sheep', 9, 10, 10, 16, 15, {});
  MODELS.chicken = (function () {
    var m = defQuad('chicken', 5, 6, 6, 8, 11, { wings: true, headAbove: true, legs: [[-2, 1], [2, 1]] });
    return m;
  })();
  MODELS.slime = (function () {
    var f = function (t) { return 'slime_' + t; };
    return {
      height: 0.65, eye: 0.4, translucent: 0.75, parts: [
        { m: partMesh('slime', [10, 10, 10], [5, 0, 5], { pz: f('hf'), all: f('bs') }), off: [0, 0, 0] }
      ]
    };
  })();
  for (var s = 0; s < PLAYER_SKINS.length; s++) MODELS['player' + s] = defHumanoid('pl' + s);
  MODELS.player = MODELS.player0;
}

// ================= init =================
R.init = function (gameCanvas) {
  if (!GL.init(gameCanvas)) return false;
  var gl = GL.gl;
  this.progChunk = GL.prog(SHADERS.chunkVS, SHADERS.chunkFS,
    ['aPos', 'aUV', 'aLight'],
    ['uPV', 'uCam', 'uSun', 'uMinL', 'uAlpha', 'uCutoff', 'uFogCol', 'uFogNear', 'uFogFar', 'uTex']);
  this.progEnt = GL.prog(SHADERS.entVS, SHADERS.entFS,
    ['aPos', 'aUV', 'aCol'],
    ['uPV', 'uM', 'uCam', 'uFogNear', 'uFogFar', 'uLight', 'uAlpha', 'uTint', 'uFogCol', 'uTex']);
  this.progLine = GL.prog(SHADERS.lineVS, SHADERS.lineFS, ['aPos'], ['uPV', 'uColor']);
  this.progSky = GL.prog(SHADERS.skyVS, SHADERS.skyFS, ['aPos'], ['uFwd', 'uRight', 'uUp', 'uTanF', 'uAspect', 'uTop', 'uMid', 'uBot', 'uRain']);
  this.progStar = GL.prog(SHADERS.starVS, SHADERS.starFS, ['aPos'], ['uPV', 'uSize', 'uAlpha']);
  if (!this.progChunk || !this.progEnt || !this.progLine || !this.progSky || !this.progStar) return false;

  this.atlasTex = GL.texture(Tex.canvas);
  buildEntityAtlas();
  this.entTex = ENT.tex; // <-- was never assigned: entities/hand rendered black
  buildModels();
  buildClouds();

  // fullscreen quad
  this.fsQuad = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, this.fsQuad);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1]), gl.STATIC_DRAW);

  // stars
  var rnd = mulberry32(424242);
  for (var i = 0; i < 420; i++) {
    var a = rnd() * Math.PI * 2, b = Math.acos(rnd() * 2 - 1);
    this.stars.push([Math.sin(b) * Math.cos(a), Math.cos(b), Math.sin(b) * Math.sin(a)]);
  }
  this.starBuf = gl.createBuffer();

  this.dyn.arr = new Float32Array(65536 * 7);
  this.dyn.buf = gl.createBuffer();
  this.lineArr = new Float32Array(4096 * 3);
  this.lineBuf = gl.createBuffer();
  return true;
};

R.reloadAtlas = function () {
  var gl = GL.gl;
  if (this.atlasTex) gl.deleteTexture(this.atlasTex);
  this.atlasTex = GL.texture(Tex.canvas);
};

// ================= clouds =================
function buildClouds() {
  var gl = GL.gl;
  var n = new Noise(777);
  var verts = [], inds = [];
  var CW = 12; // block size per cell
  var N = 24;  // cells per side
  var uvT = Tex.uv('wool_white'); // flat white tile from the block atlas
  for (var i = 0; i < N; i++) for (var j = 0; j < N; j++) {
    if (n.n2(i * 0.5, j * 0.5) < 0.58) continue;
    var x0 = i * CW, z0 = j * CW, y = 0;
    var base = verts.length / 9;
    var q = [[x0, y, z0 + CW], [x0 + CW, y, z0 + CW], [x0 + CW, y, z0], [x0, y, z0]];
    var uv = [[uvT[0], uvT[3]], [uvT[2], uvT[3]], [uvT[2], uvT[1]], [uvT[0], uvT[1]]];
    for (var v = 0; v < 4; v++) verts.push(q[v][0], q[v][1], q[v][2], uv[v][0], uv[v][1], 1, 1, 1, 1);
    inds.push(base, base + 1, base + 2, base, base + 2, base + 3);
    var base2 = verts.length / 9;
    for (var v2 = 0; v2 < 4; v2++) verts.push(q[v2][0], y - 1.5, q[v2][2], uv[v2][0], uv[v2][1], 0.92, 0.92, 0.92, 1);
    inds.push(base2, base2 + 2, base2 + 1, base2, base2 + 3, base2 + 2);
  }
  var vbo = gl.createBuffer(), ibo = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(verts), gl.STATIC_DRAW);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
  gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, GL.uint32 ? new Uint32Array(inds) : new Uint16Array(inds), gl.STATIC_DRAW);
  R.cloudMesh = { vbo: vbo, ibo: ibo, n: inds.length, i32: GL.uint32, size: N * CW };
}

// ================= dynamic quads (billboards) =================
R.dynBegin = function () { this.dyn.n = 0; };
R.dynQuad = function (vs, uvr, sky, blk) {
  var a = this.dyn.arr, n = this.dyn.n;
  if (n + 42 > a.length) return;
  var uvq = [[uvr[0], uvr[3]], [uvr[2], uvr[3]], [uvr[2], uvr[1]], [uvr[0], uvr[1]]];
  var order = [0, 1, 2, 0, 2, 3];
  for (var k = 0; k < 6; k++) {
    var v = vs[order[k]], u = uvq[order[k]];
    a[n++] = v[0]; a[n++] = v[1]; a[n++] = v[2]; a[n++] = u[0]; a[n++] = u[1];
    a[n++] = sky; a[n++] = blk;
  }
  this.dyn.n = n;
};
R.dynDraw = function (sun) {
  if (!this.dyn.n) return;
  var gl = GL.gl;
  gl.bindBuffer(gl.ARRAY_BUFFER, this.dyn.buf);
  gl.bufferData(gl.ARRAY_BUFFER, this.dyn.arr.subarray(0, this.dyn.n), gl.DYNAMIC_DRAW);
  GL.bindMesh(this.progChunk, this.dyn.buf, [['aPos', 3], ['aUV', 2], ['aLight', 2]]);
  gl.uniform1f(this.progChunk.u.uSun, sun);
  gl.drawArrays(gl.TRIANGLES, 0, this.dyn.n / 7);
};

// ================= frustum =================
var _frustum = new Float32Array(24);
function extractFrustum(m) {
  // m = PV column-major
  var f = _frustum;
  var set = function (i, a, b, c, d) {
    var l = Math.sqrt(a * a + b * b + c * c);
    f[i] = a / l; f[i + 1] = b / l; f[i + 2] = c / l; f[i + 3] = d / l;
  };
  set(0, m[3] + m[0], m[7] + m[4], m[11] + m[8], m[15] + m[12]);
  set(4, m[3] - m[0], m[7] - m[4], m[11] - m[8], m[15] - m[12]);
  set(8, m[3] + m[1], m[7] + m[5], m[11] + m[9], m[15] + m[13]);
  set(12, m[3] - m[1], m[7] - m[5], m[11] - m[9], m[15] - m[13]);
  set(16, m[3] + m[2], m[7] + m[6], m[11] + m[10], m[15] + m[14]);
  set(20, m[3] - m[2], m[7] - m[6], m[11] - m[10], m[15] - m[14]);
}
function chunkVisible(cx, cz) {
  var x0 = cx * 16, z0 = cz * 16, x1 = x0 + 16, z1 = z0 + 16;
  var f = _frustum;
  for (var i = 0; i < 24; i += 4) {
    var px = f[i] > 0 ? x1 : x0, py = f[i + 1] > 0 ? 128 : 0, pz = f[i + 2] > 0 ? z1 : z0;
    if (f[i] * px + f[i + 1] * py + f[i + 2] * pz + f[i + 3] < 0) return false;
  }
  return true;
}

// ================= chunk management =================
R.updateChunks = function (world, px, pz, budgetMs) {
  var pcx = Math.floor(px / 16), pcz = Math.floor(pz / 16);
  var dist = this.renderDist;
  // needed set
  var needed = {};
  var list = [];
  for (var dx = -dist - 1; dx <= dist + 1; dx++) for (var dz = -dist - 1; dz <= dist + 1; dz++) {
    var cx = pcx + dx, cz = pcz + dz;
    if (cx < 0 || cz < 0 || cx >= world.size / 16 || cz >= world.size / 16) continue;
    var d2 = dx * dx + dz * dz;
    if (d2 > (dist + 1.5) * (dist + 1.5)) continue;
    needed[cx + ',' + cz] = d2;
    list.push([cx, cz, d2]);
  }
  // drop far
  for (var k in Mesher.meshes) {
    if (needed[k] === undefined) Mesher.drop(k);
  }
  world.activeChunks = {};
  for (var kk in needed) world.activeChunks[kk] = true;
  // light + mesh budget
  list.sort(function (a, b) { return a[2] - b[2]; });
  var t0 = performance.now();
  for (var i = 0; i < list.length; i++) {
    var key = list[i][0] + ',' + list[i][1];
    var inRange = list[i][2] <= dist * dist + 0.5;
    if (!world.lit[key]) {
      world.ensureLight(list[i][0], list[i][1]);
      // neighbors get re-seeded through borders: mark them for potential relight
      if (performance.now() - t0 > budgetMs) return;
    }
    if (inRange && (!Mesher.meshes[key] || world.dirty[key])) {
      delete world.dirty[key];
      Mesher.build(world, list[i][0], list[i][1]);
      if (performance.now() - t0 > budgetMs) return;
    }
  }
  // dirty chunks outside list
  for (var dk in world.dirty) {
    if (needed[dk] === undefined) { delete world.dirty[dk]; continue; }
    var pp = dk.split(',');
    Mesher.build(world, +pp[0], +pp[1]);
    delete world.dirty[dk];
    if (performance.now() - t0 > budgetMs) return;
  }
};

// ================= sky colors =================
function skyColors(world, brightness) {
  var t = world.timeOfDay();
  // sun elevation: t=0 dawn, 0.25 noon, 0.5 dusk, 0.75 midnight
  var ang = (t - 0.25) * Math.PI * 2;
  var sunH = Math.sin(t * Math.PI * 2); // -1..1 (1 = noon, -1 = midnight)
  var day = Math.max(0, Math.min(1, sunH * 3 + 0.5));
  var dusk = Math.max(0, 1 - Math.abs(sunH) * 5);
  var rain = world.rain ? 0.6 : 0;
  function mix3(a, b, t2) {
    return [a[0] + (b[0] - a[0]) * t2, a[1] + (b[1] - a[1]) * t2, a[2] + (b[2] - a[2]) * t2];
  }
  var dayTop = [0.36, 0.58, 0.94], dayMid = [0.65, 0.8, 0.98], dayBot = [0.5, 0.65, 0.85];
  var nightTop = [0.008, 0.01, 0.03], nightMid = [0.03, 0.04, 0.09], nightBot = [0.02, 0.03, 0.06];
  var duskMid = [0.98, 0.52, 0.28], duskTop = [0.35, 0.3, 0.5];
  var top = mix3(nightTop, dayTop, day), mid = mix3(nightMid, dayMid, day), bot = mix3(nightBot, dayBot, day);
  mid = mix3(mid, duskMid, dusk * 0.85);
  top = mix3(top, duskTop, dusk * 0.5);
  if (rain) { top = mix3(top, [0.3, 0.32, 0.36], rain); mid = mix3(mid, [0.42, 0.44, 0.5], rain); bot = mix3(bot, [0.36, 0.38, 0.42], rain); }
  var b = 0.85 + brightness * 0.4;
  return { top: top, mid: mid, bot: bot, day: day, dusk: dusk, sunLevel: Math.max(0.14 + brightness * 0.08, day * (1 - rain * 0.35)) };
}

// ================= main frame =================
// state: {world, cam:{x,y,z,yaw,pitch}, entities, particles, time, held, target, breaking, thirdPerson, playerEnt}
R.frame = function (state, dt) {
  var gl = GL.gl, world = state.world;
  var cam = state.cam;
  R.camState = { x: cam.x, y: cam.y, z: cam.z, yaw: cam.yaw, pitch: cam.pitch };
  var bright = state.brightness || 0;
  var sky = skyColors(world, bright);
  var underwater = world.get(Math.floor(cam.x), Math.floor(cam.y), Math.floor(cam.z));
  var inWater = underwater === B.WATER, inLava = underwater === B.LAVA;

  var proj = m4persp(m4ident(), this.fov, this.W / this.H, 0.08, 800);
  var view = m4view(cam.x, cam.y, cam.z, cam.yaw, cam.pitch);
  var pv = m4mul(m4ident(), proj, view);
  extractFrustum(pv);

  var fogFar = inWater ? 24 : (inLava ? 4 : this.renderDist * 16 - 4);
  var fogNear = inWater ? 4 : (inLava ? 0.5 : fogFar * 0.7);
  var fogCol = inWater ? [0.12, 0.22, 0.45] : (inLava ? [0.7, 0.25, 0.05] : sky.mid);

  gl.viewport(0, 0, this.W, this.H);
  gl.clearColor(fogCol[0], fogCol[1], fogCol[2], 1);
  gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);

  // ---- sky ----
  if (!inWater && !inLava) {
    gl.depthMask(false);
    gl.disable(gl.DEPTH_TEST);
    this.progSky.use();
    var cy = Math.cos(cam.yaw), sy = Math.sin(cam.yaw), cp = Math.cos(cam.pitch), sp = Math.sin(cam.pitch);
    var fwd = [-sy * cp, -sp, -cy * cp], right = [cy, 0, -sy], up = [-sy * sp, cp, -cy * sp];
    gl.uniform3fv(this.progSky.u.uFwd, fwd);
    gl.uniform3fv(this.progSky.u.uRight, right);
    gl.uniform3fv(this.progSky.u.uUp, up);
    gl.uniform1f(this.progSky.u.uTanF, Math.tan(this.fov / 2));
    gl.uniform1f(this.progSky.u.uAspect, this.W / this.H);
    gl.uniform3fv(this.progSky.u.uTop, sky.top);
    gl.uniform3fv(this.progSky.u.uMid, sky.mid);
    gl.uniform3fv(this.progSky.u.uBot, sky.bot);
    gl.uniform1f(this.progSky.u.uRain, world.rain ? 1 : 0);
    gl.bindBuffer(gl.ARRAY_BUFFER, this.fsQuad);
    var loc = this.progSky.a.aPos;
    gl.enableVertexAttribArray(loc);
    gl.vertexAttribPointer(loc, 2, gl.FLOAT, false, 0, 0);
    gl.drawArrays(gl.TRIANGLES, 0, 6);

    // stars
    var starA = Math.max(0, 1 - sky.day * 2.2) * (world.rain ? 0.15 : 1);
    if (starA > 0.02) {
      this.progStar.use();
      gl.uniformMatrix4fv(this.progStar.u.uPV, false, pv);
      gl.uniform1f(this.progStar.u.uSize, 2.2);
      gl.uniform1f(this.progStar.u.uAlpha, starA);
      var rot = world.timeOfDay() * Math.PI * 2;
      var cosr = Math.cos(rot), sinr = Math.sin(rot);
      var arr = new Float32Array(this.stars.length * 3);
      for (var si = 0; si < this.stars.length; si++) {
        var st = this.stars[si];
        // rotate around east-west axis
        arr[si * 3] = st[0];
        arr[si * 3 + 1] = st[1] * cosr - st[2] * sinr;
        arr[si * 3 + 2] = st[1] * sinr + st[2] * cosr;
      }
      gl.bindBuffer(gl.ARRAY_BUFFER, this.starBuf);
      gl.bufferData(gl.ARRAY_BUFFER, arr, gl.DYNAMIC_DRAW);
      var sloc = this.progStar.a.aPos;
      gl.enableVertexAttribArray(sloc);
      gl.vertexAttribPointer(sloc, 3, gl.FLOAT, false, 0, 0);
      gl.drawArrays(gl.POINTS, 0, this.stars.length);
    }

    // sun & moon quads (billboards far away)
    this.progChunk.use();
    gl.uniformMatrix4fv(this.progChunk.u.uPV, false, pv);
    gl.uniform3f(this.progChunk.u.uCam, cam.x, cam.y, cam.z);
    gl.uniform1f(this.progChunk.u.uSun, 1);
    gl.uniform1f(this.progChunk.u.uMinL, 1);
    gl.uniform1f(this.progChunk.u.uAlpha, 1);
    gl.uniform1f(this.progChunk.u.uCutoff, 0.1);
    gl.uniform3fv(this.progChunk.u.uFogCol, sky.mid);
    gl.uniform1f(this.progChunk.u.uFogNear, 9000);
    gl.uniform1f(this.progChunk.u.uFogFar, 10000);
    gl.activeTexture(gl.TEXTURE0);
    gl.bindTexture(gl.TEXTURE_2D, this.atlasTex);
    gl.uniform1i(this.progChunk.u.uTex, 0);
    this.dynBegin();
    var sunA2 = world.timeOfDay() * Math.PI * 2; // 0=east horizon (dawn), pi/2=overhead (noon)
    var sunDir = [Math.cos(sunA2), Math.sin(sunA2), 0];
    var moonDir = [-sunDir[0], -sunDir[1], 0];
    var sunU = [0, 0, 1]; // east-west axis is X; quad spans Z & up-ish
    function skyQuad(dir, size, tile) {
      var cxq = cam.x + dir[0] * 400, cyq = cam.y + dir[1] * 400, czq = cam.z + dir[2] * 400;
      var ux = 0, uy = 0, uz = 1;
      var vx = -dir[1], vy = dir[0], vz = 0;
      var vl = Math.sqrt(vx * vx + vy * vy) || 1; vx /= vl; vy /= vl;
      var s = size;
      var vs = [
        [cxq - ux * s - vx * s, cyq - uy * s - vy * s, czq - uz * s - vz * s],
        [cxq + ux * s - vx * s, cyq + uy * s - vy * s, czq + uz * s - vz * s],
        [cxq + ux * s + vx * s, cyq + uy * s + vy * s, czq + uz * s + vz * s],
        [cxq - ux * s + vx * s, cyq - uy * s + vy * s, czq - uz * s - vz * s]
      ];
      R.dynQuad(vs, Tex.uv(tile), 1, 1);
    }
    skyQuad(sunDir, 22, 'sun');
    skyQuad(moonDir, 16, 'moon');
    this.dynDraw(1);
    gl.enable(gl.DEPTH_TEST);
    gl.depthMask(true);
  }

  // ---- common chunk program state ----
  this.progChunk.use();
  gl.uniformMatrix4fv(this.progChunk.u.uPV, false, pv);
  gl.uniform3f(this.progChunk.u.uCam, cam.x, cam.y, cam.z);
  gl.uniform1f(this.progChunk.u.uSun, sky.sunLevel);
  gl.uniform1f(this.progChunk.u.uMinL, 0.045 + bright * 0.1);
  gl.uniform1f(this.progChunk.u.uAlpha, 1);
  gl.uniform1f(this.progChunk.u.uCutoff, 0.5);
  gl.uniform3fv(this.progChunk.u.uFogCol, fogCol);
  gl.uniform1f(this.progChunk.u.uFogNear, fogNear);
  gl.uniform1f(this.progChunk.u.uFogFar, fogFar);
  gl.activeTexture(gl.TEXTURE0);
  gl.bindTexture(gl.TEXTURE_2D, this.atlasTex);
  gl.uniform1i(this.progChunk.u.uTex, 0);

  // ---- clouds ----
  if (!inWater && !inLava) {
    gl.enable(gl.BLEND);
    gl.depthMask(false);
    gl.disable(gl.CULL_FACE);
    this.progEnt.use();
    gl.uniformMatrix4fv(this.progEnt.u.uPV, false, pv);
    gl.uniform3f(this.progEnt.u.uCam, cam.x, cam.y, cam.z);
    gl.uniform1f(this.progEnt.u.uFogNear, fogFar * 1.2);
    gl.uniform1f(this.progEnt.u.uFogFar, fogFar * 2.2);
    gl.uniform1f(this.progEnt.u.uLight, sky.sunLevel * 0.9 + 0.1);
    gl.uniform1f(this.progEnt.u.uAlpha, world.rain ? 0.75 : 0.5);
    gl.uniform4f(this.progEnt.u.uTint, 1, 1, 1, 1);
    gl.uniform3fv(this.progEnt.u.uFogCol, fogCol);
    gl.activeTexture(gl.TEXTURE0);
    gl.bindTexture(gl.TEXTURE_2D, this.atlasTex); // cloud tile lives in the block atlas
    gl.uniform1i(this.progEnt.u.uTex, 0);
    var cloudSize = R.cloudMesh.size;
    var drift = (state.cloudTime || 0) * 0.6;
    // one grid-snapped copy covers the whole view distance (288x288 blocks)
    var baseX = Math.floor((cam.x - drift) / cloudSize) * cloudSize + drift;
    var baseZ = Math.floor(cam.z / cloudSize) * cloudSize;
    var m = m4chain(m4translate(baseX, 110, baseZ));
    gl.uniformMatrix4fv(this.progEnt.u.uM, false, m);
    GL.bindMesh(this.progEnt, R.cloudMesh.vbo, [['aPos', 3], ['aUV', 2], ['aCol', 4]], R.cloudMesh.ibo);
    gl.drawElements(gl.TRIANGLES, R.cloudMesh.n, R.cloudMesh.i32 ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, 0);
    gl.enable(gl.CULL_FACE);
    gl.depthMask(true);
    gl.disable(gl.BLEND);
  }

  // ---- solid chunks ----
  this.drawStats.chunks = 0; this.drawStats.tris = 0;
  this.progChunk.use();
  var visible = [];
  for (var key2 in Mesher.meshes) {
    var pp = key2.split(',');
    if (chunkVisible(+pp[0], +pp[1])) visible.push(key2);
  }
  visible.sort(function (a, b) {
    var pa = a.split(','), pb = b.split(',');
    var da = (pa[0] * 16 + 8 - cam.x) * (pa[0] * 16 + 8 - cam.x) + (pa[1] * 16 + 8 - cam.z) * (pa[1] * 16 + 8 - cam.z);
    var db = (pb[0] * 16 + 8 - cam.x) * (pb[0] * 16 + 8 - cam.x) + (pb[1] * 16 + 8 - cam.z) * (pb[1] * 16 + 8 - cam.z);
    return da - db;
  });
  for (var vi2 = 0; vi2 < visible.length; vi2++) {
    var mesh = Mesher.meshes[visible[vi2]];
    for (var pi = 0; pi < mesh.solid.length; pi++) {
      var piece = mesh.solid[pi];
      GL.bindMesh(this.progChunk, piece.vbo, [['aPos', 3], ['aUV', 2], ['aLight', 2]], piece.ibo);
      gl.drawElements(gl.TRIANGLES, piece.n, piece.i32 ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, 0);
      this.drawStats.chunks++; this.drawStats.tris += piece.n / 3;
    }
  }

  // ---- entities ----
  this.drawEntities(state, pv, cam, sky, fogNear, fogFar, fogCol);

  // ---- particles & item billboards ----
  this.progChunk.use();
  gl.enable(gl.BLEND);
  gl.depthMask(false);
  gl.disable(gl.CULL_FACE);
  this.dynBegin();
  if (state.particles && state.particles.draw) state.particles.draw(this, sky.sunLevel);
  this.dynDraw(sky.sunLevel);
  gl.enable(gl.CULL_FACE);
  gl.depthMask(true);
  gl.disable(gl.BLEND);

  // ---- water ----
  this.progChunk.use();
  gl.enable(gl.BLEND);
  gl.disable(gl.CULL_FACE);
  gl.uniform1f(this.progChunk.u.uAlpha, 0.72);
  gl.uniform1f(this.progChunk.u.uCutoff, 0.02);
  for (var wi = visible.length - 1; wi >= 0; wi--) {
    var wmesh = Mesher.meshes[visible[wi]];
    for (var wp = 0; wp < wmesh.water.length; wp++) {
      var wpiece = wmesh.water[wp];
      GL.bindMesh(this.progChunk, wpiece.vbo, [['aPos', 3], ['aUV', 2], ['aLight', 2]], wpiece.ibo);
      gl.drawElements(gl.TRIANGLES, wpiece.n, wpiece.i32 ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, 0);
    }
  }
  gl.enable(gl.CULL_FACE);
  gl.disable(gl.BLEND);
  gl.uniform1f(this.progChunk.u.uAlpha, 1);
  gl.uniform1f(this.progChunk.u.uCutoff, 0.5);

  // ---- rain ----
  if (world.rain && !inWater) this.drawRain(state, pv, cam);

  // ---- block outline + breaking ----
  if (state.target) {
    this.drawOutline(state.target, pv);
    if (state.breaking && state.breaking.prog > 0.02) {
      this.drawBreakOverlay(state.target, Math.min(9, (state.breaking.prog * 10) | 0), pv);
    }
  }

  // ---- held item / hand ----
  if (state.held !== undefined) {
    this.drawHeld(state, sky);
  }
};

// ================= entity drawing =================
R.drawEntityModel = function (model, e, pv, cam, sun, fogNear, fogFar, fogCol) {
  var gl = GL.gl;
  var M = MODELS[model];
  if (!M) return;
  var light = Math.max(0.06, Math.min(1,
    Math.max((e._lsky !== undefined ? e._lsky : 15) / 15 * sun, (e._lblk !== undefined ? e._lblk : 0) / 15)));
  var walkAmp = 0;
  var swing = 0;
  if (e.anim !== undefined) {
    swing = Math.sin(e.anim) * (e.moving ? 0.7 : 0.04);
  } else if (e.moving) {
    if (!e._anim) e._anim = 0;
    e._anim += 0.25;
    swing = Math.sin(e._anim) * 0.7;
  } else {
    if (!e._anim) e._anim = 0;
    e._anim += 0.04;
    swing = Math.sin(e._anim) * 0.04;
  }
  var hurtT = e.hurtT && e.hurtT > 0 ? 1 : 0;
  var flash = e.flash ? 1 : 0;
  var tint = hurtT ? [1.9, 0.5, 0.5] : (flash ? [2.4, 2.4, 2.4] : [1, 1, 1]);

  this.progEnt.use();
  gl.uniformMatrix4fv(this.progEnt.u.uPV, false, pv);
  gl.uniform3f(this.progEnt.u.uCam, cam.x, cam.y, cam.z);
  gl.uniform1f(this.progEnt.u.uFogNear, fogNear);
  gl.uniform1f(this.progEnt.u.uFogFar, fogFar);
  gl.uniform1f(this.progEnt.u.uLight, light);
  gl.uniform1f(this.progEnt.u.uAlpha, M.translucent || 1);
  gl.uniform4f(this.progEnt.u.uTint, tint[0], tint[1], tint[2], 1);
  gl.uniform3fv(this.progEnt.u.uFogCol, fogCol);
  gl.activeTexture(gl.TEXTURE0);
  gl.bindTexture(gl.TEXTURE_2D, this.entTex);
  gl.uniform1i(this.progEnt.u.uTex, 0);
  if (M.translucent) { gl.enable(gl.BLEND); }

  var bodyYaw = e.yaw || 0;
  var headYaw = (e.headYaw !== undefined ? e.headYaw : bodyYaw) - bodyYaw;
  var headPitch = e.pitch || 0;
  var armPose = e.armPose || 0; // radians forward (zombie)

  for (var i = 0; i < M.parts.length; i++) {
    var part = M.parts[i];
    var rot = 0, rotY2 = 0, rotX2 = 0;
    if (part.swing === 'legL') rot = swing;
    else if (part.swing === 'legR') rot = -swing;
    else if (part.swing === 'armL') rot = -swing * 0.8 - armPose;
    else if (part.swing === 'armR') rot = swing * 0.8 - armPose;
    else if (part.swing === 'wingL') rot = -(e.moving ? Math.sin(e._anim * 2.4) * 0.9 : 0);
    else if (part.swing === 'wingR') rot = e.moving ? Math.sin(e._anim * 2.4) * 0.9 : 0;
    if (part.look) { rotY2 = headYaw; rotX2 = headPitch; }
    var m = m4chain(
      m4translate(e.x, e.y, e.z),
      m4rotY(bodyYaw),
      m4translate(part.off[0] / 16, part.off[1] / 16, part.off[2] / 16),
      m4rotY(rotY2),
      part.tiltZ ? m4rotZ(part.tiltZ) : m4ident(),
      m4rotX(rot + rotX2)
    );
    gl.uniformMatrix4fv(this.progEnt.u.uM, false, m);
    GL.bindMesh(this.progEnt, part.m.vbo, [['aPos', 3], ['aUV', 2], ['aCol', 4]], part.m.ibo);
    gl.drawElements(gl.TRIANGLES, part.m.n, part.m.i32 ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, 0);
  }
  if (M.translucent) gl.disable(gl.BLEND);
};

R.drawEntities = function (state, pv, cam, sky, fogNear, fogFar, fogCol) {
  var gl = GL.gl;
  var ents = state.entities || [];
  for (var i = 0; i < ents.length; i++) {
    var e = ents[i];
    var dx = e.x - cam.x, dz = e.z - cam.z, dy = e.y - cam.y;
    var d2 = dx * dx + dy * dy + dz * dz;
    if (d2 > fogFar * fogFar * 1.2) continue;
    if (e.type === 'item' || e.type === 'xp' || e.type === 'arrow' || e.spriteBillboard) {
      continue; // drawn with billboards below
    }
    this.drawEntityModel(e.model, e, pv, cam, sky.sunLevel, fogNear, fogFar, fogCol);
  }
  // billboard entities (items, xp, arrows)
  this.progChunk.use();
  this.dynBegin();
  var t = state.time || 0;
  for (var j = 0; j < ents.length; j++) {
    var e2 = ents[j];
    if (e2.type === 'item') {
      var bob = Math.sin(t * 2 + e2.age * 2) * 0.06 + 0.12;
      var l = Math.max(0.1, Math.min(1, Math.max(e2._lsky / 15 * sky.sunLevel, e2._lblk / 15)));
      var def = idef(e2.item.id);
      var size = 0.28;
      if (def.tex && e2.item.id < 256 && !def.cross && !def.special) {
        // mini block
        this.drawMiniBlock(e2.x, e2.y + bob, e2.z, e2.item.id, size, e2.spin, l);
      } else {
        var tile = def.sprite || (def.tex && def.tex.all);
        var uv = Tex.uv(tile);
        var cy2 = e2.y + bob + size / 2;
        this.dynQuad([
          [e2.x - size, cy2 - size, e2.z], [e2.x + size, cy2 - size, e2.z],
          [e2.x + size, cy2 + size, e2.z], [e2.x - size, cy2 + size, e2.z]
        ], uv, l, l);
      }
    } else if (e2.type === 'xp') {
      var l2 = 1;
      var s2 = 0.09 + Math.sin(t * 3 + e2.age) * 0.015;
      this.dynQuad([
        [e2.x - s2, e2.y - s2, e2.z], [e2.x + s2, e2.y - s2, e2.z],
        [e2.x + s2, e2.y + s2, e2.z], [e2.x - s2, e2.y + s2, e2.z]
      ], Tex.uv('p_xp'), l2, l2);
    } else if (e2.type === 'arrow') {
      // oriented thin quad
      var yawA = Math.atan2(e2.vz, e2.vx);
      var len = 0.5, w2 = 0.03;
      var cx3 = e2.x, cy3 = e2.y, cz3 = e2.z;
      var dxA = Math.cos(yawA) * len / 2, dzA = Math.sin(yawA) * len / 2;
      var la = Math.max(0.1, Math.max(e2._lsky / 15 * sky.sunLevel, e2._lblk / 15));
      this.dynQuad([
        [cx3 - dxA, cy3 - w2, cz3 - dzA], [cx3 + dxA, cy3 - w2, cz3 + dzA],
        [cx3 + dxA, cy3 + w2, cz3 + dzA], [cx3 - dxA, cy3 + w2, cz3 - dzA]
      ], Tex.uv('arrow'), la, la);
    }
  }
  if (state.particles && state.particles.drawBillboards) {
    // particles also drawn here with light
  }
  this.dynDraw(sky.sunLevel);
};

R.drawMiniBlock = function (x, y, z, id, size, spin, light) {
  var def = BD[id];
  var t = def.tex;
  var top = t.all || t.top || t.side, side = t.all || t.side;
  var uvT = Tex.uv(top), uvS = Tex.uv(side);
  var s = size;
  var c = [[x - s, y - s, z - s], [x + s, y - s, z - s], [x + s, y + s, z - s], [x - s, y + s, z - s]];
  // simple: top + 2 sides facing viewer-ish; spin around Y
  var cs = Math.cos(spin || 0), sn = Math.sin(spin || 0);
  function rot(p) { return [x + (p[0] - x) * cs - (p[2] - z) * sn, p[1], z + (p[0] - x) * sn + (p[2] - z) * cs]; }
  var topQ = [rot([x - s, y + s, z - s]), rot([x + s, y + s, z - s]), rot([x + s, y + s, z + s]), rot([x - s, y + s, z + s])];
  var f1 = [rot([x - s, y - s, z + s]), rot([x + s, y - s, z + s]), rot([x + s, y + s, z + s]), rot([x - s, y + s, z + s])];
  var f2 = [rot([x - s, y - s, z - s]), rot([x + s, y - s, z - s]), rot([x + s, y + s, z - s]), rot([x - s, y + s, z - s])];
  var m = light;
  this.dynQuad(topQ, uvT, m, m);
  this.dynQuad(f1, uvS, m * 0.8, m * 0.8);
  this.dynQuad(f2, uvS, m * 0.65, m * 0.65);
};

// ================= outline / break overlay =================
R.drawOutline = function (target, pv) {
  var gl = GL.gl;
  var x = target.x, y = target.y, z = target.z, e = 0.004;
  var x0 = x - e, y0 = y - e, z0 = z - e, x1 = x + 1 + e, y1 = y + 1 + e, z1 = z + 1 + e;
  var L = [
    x0, y0, z0, x1, y0, z0, x1, y0, z0, x1, y0, z1, x1, y0, z1, x0, y0, z1, x0, y0, z1, x0, y0, z0,
    x0, y1, z0, x1, y1, z0, x1, y1, z0, x1, y1, z1, x1, y1, z1, x0, y1, z1, x0, y1, z1, x0, y1, z0,
    x0, y0, z0, x0, y1, z0, x1, y0, z0, x1, y1, z0, x1, y0, z1, x1, y1, z1, x0, y0, z1, x0, y1, z1
  ];
  this.progLine.use();
  gl.uniformMatrix4fv(this.progLine.u.uPV, false, pv);
  gl.uniform4f(this.progLine.u.uColor, 0, 0, 0, 0.75);
  gl.bindBuffer(gl.ARRAY_BUFFER, this.lineBuf);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(L), gl.DYNAMIC_DRAW);
  var loc = this.progLine.a.aPos;
  gl.enableVertexAttribArray(loc);
  gl.vertexAttribPointer(loc, 3, gl.FLOAT, false, 0, 0);
  gl.enable(gl.BLEND);
  gl.lineWidth(2);
  gl.drawArrays(gl.LINES, 0, 24);
  gl.disable(gl.BLEND);
};

R.drawBreakOverlay = function (target, stage, pv) {
  var gl = GL.gl;
  var x = target.x, y = target.y, z = target.z, e = 0.006;
  this.progChunk.use();
  gl.uniformMatrix4fv(this.progChunk.u.uPV, false, pv);
  this.dynBegin();
  var uv = Tex.uv('destroy_' + stage);
  var x0 = x - e, y0 = y - e, z0 = z - e, x1 = x + 1 + e, y1 = y + 1 + e, z1 = z + 1 + e;
  var q = [
    [[x0, y0, z1], [x1, y0, z1], [x1, y1, z1], [x0, y1, z1]],
    [[x1, y0, z0], [x0, y0, z0], [x0, y1, z0], [x1, y1, z0]],
    [[x0, y0, z0], [x0, y0, z1], [x0, y1, z1], [x0, y1, z0]],
    [[x1, y0, z1], [x1, y0, z0], [x1, y1, z0], [x1, y1, z1]],
    [[x0, y1, z1], [x1, y1, z1], [x1, y1, z0], [x0, y1, z0]],
    [[x0, y0, z0], [x1, y0, z0], [x1, y0, z1], [x0, y0, z1]]
  ];
  for (var i = 0; i < 6; i++) this.dynQuad(q[i], uv, 1, 1);
  gl.enable(gl.BLEND);
  this.dynDraw(1);
  gl.disable(gl.BLEND);
};

// ================= rain =================
R.drawRain = function (state, pv, cam) {
  var gl = GL.gl;
  var world = state.world;
  this.progChunk.use();
  gl.enable(gl.BLEND);
  gl.depthMask(false);
  gl.disable(gl.CULL_FACE);
  gl.uniform1f(this.progChunk.u.uAlpha, 0.5);
  this.dynBegin();
  var uv = Tex.uv('water');
  var t = state.time || 0;
  var rnd = mulberry32(((t * 10) | 0) ^ 987);
  for (var i = 0; i < 140; i++) {
    var rx = cam.x + (rnd() - 0.5) * 28, rz = cam.z + (rnd() - 0.5) * 28;
    var bx = Math.floor(rx), bz = Math.floor(rz);
    if (bx < 0 || bz < 0 || bx >= world.size || bz >= world.size) continue;
    if (world.biome[bx * world.size + bz] === WG.BIOME.DESERT) continue;
    var top = world.hmap[bx * world.size + bz] + 1;
    if (top < cam.y - 12) continue;
    var phase = (t * 18 + i * 0.37) % 24;
    var ry = Math.min(top, cam.y + 14) - phase;
    if (ry < top - 2) continue;
    var h = 0.6;
    this.dynQuad([
      [rx - 0.02, ry - h, rz], [rx + 0.02, ry - h, rz],
      [rx + 0.02, ry, rz], [rx - 0.02, ry, rz]
    ], uv, 0.8, 0.8);
  }
  this.dynDraw(1);
  gl.enable(gl.CULL_FACE);
  gl.depthMask(true);
  gl.disable(gl.BLEND);
  gl.uniform1f(this.progChunk.u.uAlpha, 1);
};

// ================= held item / first-person hand =================
R.drawHeld = function (state, sky) {
  var gl = GL.gl;
  var item = state.held;
  var swing = state.swing || 0; // 0..1 progress
  var eq = state.equipAnim || 0; // 0..1 (1 = just switched)
  gl.clear(gl.DEPTH_BUFFER_BIT);
  var proj = m4persp(m4ident(), this.fov, this.W / this.H, 0.05, 10);
  var light = state.heldLight !== undefined ? state.heldLight : 1;
  var bob = state.handBob || 0;

  var sw = Math.sin(swing * Math.PI);
  var sX = 0.62 - sw * 0.28, sY = -0.58 + bob - eq * 0.5 + sw * 0.18, sZ = -0.9 + sw * 0.12;
  var rotY = 0.78 - sw * 1.1, rotX = sw * -0.7;

  if (item && item.id) {
    var def = idef(item.id);
    if (item.id < 256 && def.tex && !def.cross && !def.special && !def.slab) {
      // block in hand
      this.progEnt.use();
      gl.uniformMatrix4fv(this.progEnt.u.uPV, false, proj);
      gl.uniform3f(this.progEnt.u.uCam, 0, 0, 0);
      gl.uniform1f(this.progEnt.u.uFogNear, 100);
      gl.uniform1f(this.progEnt.u.uFogFar, 200);
      gl.uniform1f(this.progEnt.u.uLight, light);
      gl.uniform1f(this.progEnt.u.uAlpha, 1);
      gl.uniform4f(this.progEnt.u.uTint, 1, 1, 1, 1);
      gl.uniform3f(this.progEnt.u.uFogCol, 0, 0, 0);
      gl.activeTexture(gl.TEXTURE0);
      gl.bindTexture(gl.TEXTURE_2D, this.atlasTex); // block tiles live in the main atlas
      gl.uniform1i(this.progEnt.u.uTex, 0);
      var m = m4chain(
        m4translate(sX, sY, sZ),
        m4rotY(rotY), m4rotX(rotX), m4scale(0.32, 0.32, 0.32)
      );
      gl.uniformMatrix4fv(this.progEnt.u.uM, false, m);
      var bm = this.blockDropMesh(item.id);
      GL.bindMesh(this.progEnt, bm.vbo, [['aPos', 3], ['aUV', 2], ['aCol', 4]], bm.ibo);
      gl.drawElements(gl.TRIANGLES, bm.n, bm.i32 ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, 0);
      return;
    }
  }
  // sprite item or empty hand: draw via chunk prog quad OR arm box
  if (item && item.id) {
    var def2 = idef(item.id);
    var tile = def2.sprite || (def2.tex && def2.tex.all) || 'stone';
    this.progChunk.use();
    gl.uniformMatrix4fv(this.progChunk.u.uPV, false, proj);
    gl.uniform3f(this.progChunk.u.uCam, 0, 0, 0);
    gl.uniform1f(this.progChunk.u.uSun, 1);
    gl.uniform1f(this.progChunk.u.uMinL, light);
    gl.uniform1f(this.progChunk.u.uAlpha, 1);
    gl.uniform1f(this.progChunk.u.uCutoff, 0.1);
    gl.uniform3f(this.progChunk.u.uFogCol, 0, 0, 0);
    gl.uniform1f(this.progChunk.u.uFogNear, 100);
    gl.uniform1f(this.progChunk.u.uFogFar, 200);
    gl.activeTexture(gl.TEXTURE0);
    gl.bindTexture(gl.TEXTURE_2D, this.atlasTex);
    gl.uniform1i(this.progChunk.u.uTex, 0);
    this.dynBegin();
    var s = 0.34;
    var cxq = sX, cyq = sY + s / 2, czq = sZ;
    this.dynQuad([
      [cxq - s, cyq - s, czq], [cxq + s, cyq - s, czq],
      [cxq + s, cyq + s, czq], [cxq - s, cyq + s, czq]
    ], Tex.uv(tile), light, light);
    // apply swing tilt by rotating? (kept simple)
    this.dynDraw(1);
    return;
  }
  // empty hand
  this.progEnt.use();
  gl.uniformMatrix4fv(this.progEnt.u.uPV, false, proj);
  gl.uniform3f(this.progEnt.u.uCam, 0, 0, 0);
  gl.uniform1f(this.progEnt.u.uFogNear, 100);
  gl.uniform1f(this.progEnt.u.uFogFar, 200);
  gl.uniform1f(this.progEnt.u.uLight, light);
  gl.uniform1f(this.progEnt.u.uAlpha, 1);
  gl.uniform4f(this.progEnt.u.uTint, 1, 1, 1, 1);
  gl.uniform3f(this.progEnt.u.uFogCol, 0, 0, 0);
  gl.activeTexture(gl.TEXTURE0);
  gl.bindTexture(gl.TEXTURE_2D, this.entTex);
  gl.uniform1i(this.progEnt.u.uTex, 0);
  var skinIdx = state.skinIdx || 0;
  var armMesh = partMesh('pl' + skinIdx, [4, 12, 4], [2, 12, 2], { all: 'pl' + skinIdx + '_ar' });
  var mh = m4chain(
    m4translate(0.6, -0.15 + bob - eq * 0.45, -0.8),
    m4rotY(-0.3), m4rotX(0.5 - sw * 1.3)
  );
  gl.uniformMatrix4fv(this.progEnt.u.uM, false, mh);
  GL.bindMesh(this.progEnt, armMesh.vbo, [['aPos', 3], ['aUV', 2], ['aCol', 4]], armMesh.ibo);
  gl.drawElements(gl.TRIANGLES, armMesh.n, armMesh.i32 ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, 0);
};

// unit block mesh for held items (uses block atlas via entity program? use ent atlas approach won't work —
// block tiles live in main atlas; draw via a mini prog using chunk-style attrs. Reuse progEnt with aCol=shade.
R.blockDropMesh = function (id) {
  if (this.blockDropCache[id]) return this.blockDropCache[id];
  var def = BD[id];
  var t = def.tex;
  var tiles = {
    py: t.all || t.top || t.side, ny: t.all || t.bot || t.side,
    px: t.all || t.side, nx: t.all || t.side,
    pz: t.all || (t.front || t.side), nz: t.all || t.side
  };
  var verts = [], inds = [];
  var faces = [
    { key: 'px', c: [[1, 0, 1], [1, 0, 0], [1, 1, 0], [1, 1, 1]], shade: 0.7 },
    { key: 'nx', c: [[0, 0, 0], [0, 0, 1], [0, 1, 1], [0, 1, 0]], shade: 0.7 },
    { key: 'py', c: [[0, 1, 1], [1, 1, 1], [1, 1, 0], [0, 1, 0]], shade: 1.0 },
    { key: 'ny', c: [[0, 0, 0], [1, 0, 0], [1, 0, 1], [0, 0, 1]], shade: 0.55 },
    { key: 'pz', c: [[0, 0, 1], [1, 0, 1], [1, 1, 1], [0, 1, 1]], shade: 0.86 },
    { key: 'nz', c: [[1, 0, 0], [0, 0, 0], [0, 1, 0], [1, 1, 0]], shade: 0.86 }
  ];
  var O = 0.5;
  for (var f = 0; f < faces.length; f++) {
    var fc = faces[f];
    var uv = Tex.uv(tiles[fc.key]);
    var base = verts.length / 9;
    var uvq = [[uv[0], uv[3]], [uv[2], uv[3]], [uv[2], uv[1]], [uv[0], uv[1]]];
    for (var v = 0; v < 4; v++) {
      verts.push(fc.c[v][0] - O, fc.c[v][1] - O, fc.c[v][2] - O, uvq[v][0], uvq[v][1], fc.shade, fc.shade, fc.shade, 1);
    }
    inds.push(base, base + 1, base + 2, base, base + 2, base + 3);
  }
  var gl = GL.gl;
  var vbo = gl.createBuffer(), ibo = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, vbo);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(verts), gl.STATIC_DRAW);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
  gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, GL.uint32 ? new Uint32Array(inds) : new Uint16Array(inds), gl.STATIC_DRAW);
  var m = { vbo: vbo, ibo: ibo, n: inds.length, i32: GL.uint32 };
  this.blockDropCache[id] = m;
  return m;
};

window.R = R;
window.MODELS = MODELS;
window.PLAYER_SKINS = PLAYER_SKINS;
window.ENT = ENT;

</script>
<script>
// ============================================================
// entities.js — mobs & AI, shared voxel physics, item drops,
// XP orbs, arrows, primed TNT, and the particle system
// ============================================================
'use strict';

var GAME = null; // set by main.js: {world, player, hurtPlayer, ach, ...}

// ---------------- shared AABB voxel physics ----------------
function boxSolid(world, x0, y0, z0, x1, y1, z1) {
  var bx0 = Math.floor(x0), bx1 = Math.floor(x1);
  var by0 = Math.floor(y0), by1 = Math.floor(y1);
  var bz0 = Math.floor(z0), bz1 = Math.floor(z1);
  for (var x = bx0; x <= bx1; x++) for (var y = by0; y <= by1; y++) for (var z = bz0; z <= bz1; z++) {
    if (solidAt(world.get(x, y, z))) return true;
  }
  return false;
}

// e: {x,y,z (feet center), vx,vy,vz, w (half-width), h}
function physMove(world, e, dt) {
  var w = e.w, h = e.h;
  e.onGround = false;
  // X axis
  var nx = e.x + e.vx * dt;
  if (boxSolid(world, nx - w, e.y + 0.001, e.z - w, nx + w, e.y + h - 0.001, e.z + w)) {
    if (e.vx > 0) nx = Math.floor(nx + w) - w - 0.001;
    else if (e.vx < 0) nx = Math.floor(nx - w) + 1 + w + 0.001;
    e.vx = 0;
    e.hitWall = true;
  } else e.hitWall = false;
  e.x = nx;
  // Z axis
  var nz = e.z + e.vz * dt;
  if (boxSolid(world, e.x - w, e.y + 0.001, nz - w, e.x + w, e.y + h - 0.001, nz + w)) {
    if (e.vz > 0) nz = Math.floor(nz + w) - w - 0.001;
    else if (e.vz < 0) nz = Math.floor(nz - w) + 1 + w + 0.001;
    e.vz = 0;
    e.hitWall = true;
  } else e.hitWall = e.hitWall || false;
  e.z = nz;
  // Y axis
  var ny = e.y + e.vy * dt;
  if (boxSolid(world, e.x - w, ny, e.z - w, e.x + w, ny + h, e.z + w)) {
    if (e.vy > 0) { ny = Math.floor(ny + h) - h - 0.001; }
    else { ny = Math.floor(ny) + 1; e.onGround = true; }
    e.vy = 0;
  }
  e.y = ny;
  // ladder / climbable
  var inLadder = world.get(Math.floor(e.x), Math.floor(e.y + 0.5), Math.floor(e.z));
  e.onLadder = BD[inLadder].climbable;
  if (e.onLadder) {
    e.vy = Math.max(e.vy, -2);
    if (e.climbUp) e.vy = 2.2;
  }
  // liquid state
  var feet = world.get(Math.floor(e.x), Math.floor(e.y + 0.2), Math.floor(e.z));
  var head = world.get(Math.floor(e.x), Math.floor(e.y + h * 0.8), Math.floor(e.z));
  e.inWater = feet === B.WATER || head === B.WATER;
  e.inLava = feet === B.LAVA || head === B.LAVA;
  // fall distance
  if (!e.onGround && e.vy < 0 && !e.inWater && !e.onLadder) {
    e.fallDist = (e.fallDist || 0) - e.vy * dt;
  } else if (e.onGround) {
    e.landVel = e.fallDist;
    e.fallDist = 0;
  } else e.fallDist = e.inWater || e.onLadder ? 0 : e.fallDist;
}

function applyFallDamage(e, mult) {
  var d = (e.landVel || 0) - 3.2;
  e.landVel = 0;
  if (d > 0.3) Entities.hurt(e, Math.round(d * (mult === undefined ? 1 : mult)), null, 'fall');
}

// ---------------- mob registry ----------------
var MOBS = {
  zombie: {
    hp: 20, speed: 2.3, hostile: true, model: 'zombie', w: 0.3, h: 1.9,
    dmg: 3, burns: true, sight: 18, sound: 'zombie', armPose: 1.45,
    drops: [{ id: 'rotten_flesh', n: [0, 2] }], xp: 5
  },
  skeleton: {
    hp: 20, speed: 2.4, hostile: true, model: 'skeleton', w: 0.3, h: 1.9,
    ranged: true, burns: true, sight: 18, sound: 'skeleton', armPose: 0.8,
    drops: [{ id: 'bone', n: [0, 2] }, { id: 'arrow', n: [0, 2] }], xp: 5
  },
  spider: {
    hp: 16, speed: 2.9, hostile: 'dark', model: 'spider', w: 0.65, h: 0.9,
    dmg: 2, sight: 16, sound: 'spider', canClimb: true,
    drops: [{ id: 'string', n: [0, 2] }], xp: 5
  },
  creeper: {
    hp: 20, speed: 2.4, hostile: true, model: 'creeper', w: 0.3, h: 1.7,
    creeper: true, sight: 18,
    drops: [{ id: 'gunpowder', n: [0, 2] }], xp: 5
  },
  slime: {
    hp: 4, speed: 1.8, hostile: true, model: 'slime', w: 0.5, h: 0.65,
    dmg: 2, hop: true, sight: 14, sound: null,
    drops: [{ id: 'slimeball', n: [0, 2] }], xp: 2, splits: 2
  },
  cow: {
    hp: 10, speed: 1.6, passive: true, model: 'cow', w: 0.45, h: 1.3,
    sound: 'cow', lured: 'wheat',
    drops: [{ id: 'beef_raw', n: [1, 3] }, { id: 'leather', n: [0, 2] }], xp: 1
  },
  pig: {
    hp: 10, speed: 1.6, passive: true, model: 'pig', w: 0.45, h: 0.9,
    sound: 'pig',
    drops: [{ id: 'porkchop_raw', n: [1, 3] }], xp: 1
  },
  sheep: {
    hp: 8, speed: 1.6, passive: true, model: 'sheep', w: 0.45, h: 1.2,
    sound: 'sheep', lured: 'wheat', shearable: true,
    drops: [{ id: 'WOOL_WHITE', n: [1, 1] }], xp: 1
  },
  chicken: {
    hp: 4, speed: 1.4, passive: true, model: 'chicken', w: 0.25, h: 0.7,
    sound: 'chicken', lured: 'seeds', slowFall: true,
    drops: [{ id: 'feather', n: [0, 2] }, { id: 'chicken_raw', n: [1, 1] }], xp: 1
  }
};

// ---------------- entity manager ----------------
var Entities = {
  list: [],
  spawnTimer: 0,
  soundTimer: 0,

  clear: function () { this.list = []; },

  spawnMob: function (type, x, y, z) {
    var d = MOBS[type];
    var e = {
      type: 'mob', mob: type, model: d.model, x: x, y: y, z: z,
      vx: 0, vy: 0, vz: 0, yaw: Math.random() * Math.PI * 2, headYaw: 0, pitch: 0,
      w: d.w, h: d.h, hp: d.hp, maxHp: d.hp, hurtT: 0, dead: false, age: 0,
      state: 'idle', stateT: Math.random() * 3, tx: x, tz: z, moving: false,
      attackCd: 0, fuse: -1, fallDist: 0, sheared: false, eggT: 20 + Math.random() * 60
    };
    e.headYaw = e.yaw;
    this.list.push(e);
    return e;
  },

  spawnItem: function (item, x, y, z, vx, vy, vz, delay) {
    if (!item || item.n === undefined || item.n === null || isNaN(item.n) || item.n <= 0) {
      if (item && item.id !== undefined && !isNaN(item.n)) { /* n<=0: skip */ }
      else item = { id: item ? item.id : B.DIRT, n: 1 };
      if (isNaN(item.n) || item.n <= 0) item.n = 1;
    }
    var e = {
      type: 'item', item: item, x: x, y: y, z: z,
      vx: vx || (Math.random() - 0.5) * 2.4, vy: vy || 3.2, vz: vz || (Math.random() - 0.5) * 2.4,
      w: 0.12, h: 0.24, age: 0, pickupDelay: delay || 0.6, spin: Math.random() * 6.28,
      _lsky: 15, _lblk: 0
    };
    this.list.push(e);
    return e;
  },

  spawnXP: function (n, x, y, z) {
    while (n > 0) {
      var take = Math.min(n, 3);
      n -= take;
      this.list.push({
        type: 'xp', val: take, x: x, y: y, z: z,
        vx: (Math.random() - 0.5) * 3, vy: 2 + Math.random() * 2, vz: (Math.random() - 0.5) * 3,
        w: 0.1, h: 0.2, age: 0, _lsky: 15, _lblk: 0
      });
    }
  },

  spawnArrow: function (x, y, z, dx, dy, dz, speed, owner, dmg) {
    this.list.push({
      type: 'arrow', x: x, y: y, z: z,
      vx: dx * speed, vy: dy * speed, vz: dz * speed,
      w: 0.05, h: 0.05, age: 0, owner: owner, dmg: dmg || 3, stuck: false,
      _lsky: 15, _lblk: 0, crit: false
    });
    SND.play('bow');
  },

  spawnTNT: function (x, y, z, fuse) {
    this.list.push({
      type: 'tnt', x: x + 0.5, y: y, z: z + 0.5, vx: 0, vy: 2.4, vz: 0,
      w: 0.49, h: 0.98, fuse: fuse || 4, age: 0, _lsky: 15, _lblk: 0
    });
    SND.play('fuse', { vol: 0.7 });
  },

  hurt: function (e, dmg, from, cause) {
    if (e.dead || e.hurtT > 0.15) return false;
    if (e.type === 'mob' || e.type === 'bot') {
      e.hp -= dmg;
      e.hurtT = 0.5;
      // knockback
      if (from) {
        var dx = e.x - from.x, dz = e.z - from.z;
        var l = Math.sqrt(dx * dx + dz * dz) || 1;
        e.vx += dx / l * 6; e.vz += dz / l * 6; e.vy = Math.max(e.vy, 4.2);
      }
      var d = MOBS[e.mob];
      if (e.type === 'mob' && d && d.sound && Math.random() < 0.8) SND.play(d.sound);
      if (e.type === 'bot' && e.onHurt) e.onHurt(dmg, from);
      if (e.hp <= 0) { this.kill(e, from, cause); return true; }
      if (e.type === 'mob' && d && d.passive) { e.state = 'panic'; e.stateT = 4; }
    } else if (e.type === 'tnt') {
      // nothing
    }
    return false;
  },

  kill: function (e, from, cause) {
    e.dead = true;
    if (GAME && GAME.onEntityKilled) GAME.onEntityKilled(e, from, cause);
    if (e.type === 'mob') {
      var d = MOBS[e.mob];
      SND.play('die', { vol: 0.5 });
      // drops
      for (var i = 0; i < d.drops.length; i++) {
        var dr = d.drops[i];
        var n = dr.n[0] + ((Math.random() * (dr.n[1] - dr.n[0] + 1)) | 0);
        if (n > 0) this.spawnItem({ id: iid(dr.id), n: n }, e.x, e.y + 0.4, e.z);
      }
      if (d.xp && GAME && GAME.world && GAME.world.mode !== 'creative') this.spawnXP(d.xp, e.x, e.y + 0.4, e.z);
      // smoke puff
      for (var p = 0; p < 8; p++) Particles.spawn('smoke', e.x, e.y + e.h * 0.6, e.z, {});
      // slime splits
      if (d.splits && e.split < 2) {
        for (var s = 0; s < 2; s++) {
          var sm = this.spawnMob('slime', e.x + (Math.random() - 0.5), e.y, e.z + (Math.random() - 0.5));
          sm.split = (e.split || 0) + 1;
          sm.hp = sm.maxHp = 4 - sm.split;
          sm.w = 0.5 - sm.split * 0.15; sm.h = 0.65 - sm.split * 0.18;
          sm.model = 'slime';
        }
      }
    }
  },

  // ---------------- main tick ----------------
  tick: function (dt, world, player) {
    this.spawnTimer -= dt;
    if (this.spawnTimer <= 0) {
      this.spawnTimer = 1.5;
      this.trySpawns(world, player);
    }
    this.soundTimer -= dt;
    if (this.soundTimer <= 0) {
      this.soundTimer = 4 + Math.random() * 4;
      this.ambientSounds(world, player);
    }
    var list = this.list;
    for (var i = list.length - 1; i >= 0; i--) {
      var e = list[i];
      e.age += dt;
      if (e.hurtT > 0) e.hurtT -= dt;
      if (e.dead || e.remove) { list.splice(i, 1); continue; }
      var distP = Math.sqrt((e.x - player.x) * (e.x - player.x) + (e.z - player.z) * (e.z - player.z));
      if (distP > 90 && e.type === 'mob' && MOBS[e.mob].hostile) { list.splice(i, 1); continue; }
      if (e.type === 'item' && e.age > 300) { list.splice(i, 1); continue; }
      if (e.type === 'xp' && e.age > 120) { list.splice(i, 1); continue; }
      switch (e.type) {
        case 'mob': this.tickMob(e, dt, world, player); break;
        case 'item': this.tickItem(e, dt, world, player); break;
        case 'xp': this.tickXP(e, dt, world, player); break;
        case 'arrow': this.tickArrow(e, dt, world, player); break;
        case 'tnt': this.tickTNT(e, dt, world); break;
        case 'bot': if (e.tickFn) e.tickFn(e, dt); break;
      }
      // light cache for rendering (every ~0.4s)
      e._lightT = (e._lightT || 0) - dt;
      if (e._lightT <= 0) {
        e._lightT = 0.4;
        var ly = Math.min(127, Math.floor(e.y + e.h * 0.7));
        e._lsky = world.skyAt(Math.floor(e.x), ly, Math.floor(e.z));
        e._lblk = world.blkAt(Math.floor(e.x), ly, Math.floor(e.z));
      }
    }
  },

  tickMob: function (e, dt, world, player) {
    var d = MOBS[e.mob];
    var dx = player.x - e.x, dz = player.z - e.z;
    var distP = Math.sqrt(dx * dx + dz * dz + (player.y - e.y) * (player.y - e.y));
    e.stateT -= dt;
    if (e.attackCd > 0) e.attackCd -= dt;

    // daylight burning
    if (d.burns && world && !world.isNight()) {
      var hy = Math.floor(e.y + e.h);
      if (world.skyAt(Math.floor(e.x), hy, Math.floor(e.z)) >= 14) {
        e.burnT = (e.burnT || 0) + dt;
        if (e.burnT > 1) {
          e.burnT = 0;
          this.hurt(e, 2, null, 'fire');
          Particles.spawn('flame', e.x, e.y + e.h * 0.8, e.z, {});
        }
      }
    }

    // decide behavior
    var hostileNow = d.hostile === true || (d.hostile === 'dark' && world.lightAt(Math.floor(e.x), Math.floor(e.y), Math.floor(e.z)) < 8);
    var target = null;
    if (hostileNow && distP < d.sight && !player.dead && !(GAME && GAME.hidePlayer)) target = player;
    if (e.type === 'mob' && d.passive && e.state === 'panic' && e.stateT <= 0) e.state = 'idle';
    // lure: passive follows held food
    var lured = false;
    if (d.passive && d.lured && player.heldItem && idef(player.heldItem.id).key === d.lured && distP < 8) {
      lured = true;
      if (distP > 2.2) target = player;
    }

    var speed = d.speed;
    if (e.state === 'panic') speed *= 1.7;

    if (target && !lured) {
      // --- chase / attack ---
      e.moving = true;
      e.tx = target.x; e.tz = target.z;
      e.yaw = Math.atan2(target.x - e.x, target.z - e.z);
      e.headYaw = e.yaw;
      e.pitch = -Math.atan2(target.y + 1.2 - (e.y + e.h * 0.85), distP) * 0.7;
      if (d.ranged) {
        // skeleton: keep distance, shoot
        var want = 8;
        if (distP > want + 2) { this.stepToward(e, target.x, target.z, speed, dt, world); }
        else if (distP < want - 3) { this.stepToward(e, e.x * 2 - target.x, e.z * 2 - target.z, speed * 0.8, dt, world); }
        else { e.vx *= 0.8; e.vz *= 0.8; }
        if (e.attackCd <= 0 && distP < 14) {
          e.attackCd = 2.2;
          var ay = e.y + e.h * 0.82;
          var ddx = target.x - e.x, ddy = (target.y + 0.9) - ay, ddz = target.z - e.z;
          var dl = Math.sqrt(ddx * ddx + ddy * ddy + ddz * ddz) || 1;
          var sp = 16;
          this.spawnArrow(e.x, ay, e.z, ddx / dl, ddy / dl + dl * 0.012, ddz / dl, sp, e, 3);
        }
      } else if (d.creeper) {
        this.stepToward(e, target.x, target.z, speed, dt, world);
        if (distP < 2.6) {
          if (e.fuse < 0) { e.fuse = 1.5; SND.play('fuse'); }
        } else if (e.fuse >= 0 && distP > 5) e.fuse = -1;
        if (e.fuse >= 0) {
          e.fuse -= dt;
          e.flash = (Math.sin(e.age * 24) > 0);
          if (e.fuse <= 0) { this.explode(e, world); return; }
        } else e.flash = false;
      } else {
        this.stepToward(e, target.x, target.z, speed, dt, world);
        if (d.hop && e.onGround) { e.vy = 6.4; }
        // melee
        if (distP < 1.6 && e.attackCd <= 0 && Math.abs(player.y - e.y) < 2) {
          e.attackCd = 1;
          GAME.hurtPlayer(d.dmg * (world.diff >= 3 ? 1.4 : world.diff === 1 ? 0.8 : 1), e);
        }
      }
    } else if (lured && target) {
      e.moving = true;
      e.yaw = Math.atan2(target.x - e.x, target.z - e.z);
      this.stepToward(e, target.x, target.z, speed * 0.8, dt, world);
    } else {
      // --- wander / idle ---
      if (e.state === 'panic') {
        if (e.stateT > 0) {
          e.moving = true;
          var away = Math.atan2(e.x - player.x, e.z - player.z);
          this.stepToward(e, e.x + Math.sin(away) * 8, e.z + Math.cos(away) * 8, speed, dt, world);
        } else e.state = 'idle';
      } else if (e.state === 'idle') {
        e.moving = false;
        e.vx *= 0.8; e.vz *= 0.8;
        if (e.stateT <= 0) {
          e.state = 'walk';
          e.stateT = 2 + Math.random() * 4;
          var a = Math.random() * Math.PI * 2;
          e.tx = e.x + Math.cos(a) * (4 + Math.random() * 8);
          e.tz = e.z + Math.sin(a) * (4 + Math.random() * 8);
          e.yaw = a;
        }
      } else if (e.state === 'walk') {
        e.moving = true;
        this.stepToward(e, e.tx, e.tz, speed * 0.55, dt, world);
        if (e.stateT <= 0 || (Math.abs(e.tx - e.x) < 1 && Math.abs(e.tz - e.z) < 1)) {
          e.state = 'idle';
          e.stateT = 1 + Math.random() * 5;
        }
      }
      e.headYaw = e.yaw + Math.sin(e.age * 0.35) * 0.4;
      e.pitch = 0;
    }

    // chicken specifics
    if (e.mob === 'chicken') {
      e.eggT -= dt;
      if (e.eggT <= 0) {
        e.eggT = 60 + Math.random() * 120;
        this.spawnItem({ id: IT.egg, n: 1 }, e.x, e.y + 0.2, e.z);
        SND.play('chicken');
      }
    }
    // sheep regrow wool
    if (e.mob === 'sheep' && e.sheared) {
      e.regrowT = (e.regrowT || 0) + dt;
      if (e.regrowT > 90) { e.sheared = false; e.regrowT = 0; }
    }

    // physics
    e.vy -= (e.inWater ? 6 : 26) * dt;
    if (e.inWater) { e.vy = Math.max(e.vy, -1.6); if (hostileNow || e.moving) e.vy = Math.max(e.vy, 2); }
    if (d.slowFall && e.vy < -1.8) e.vy = -1.8;
    var prevGround = e.onGround;
    physMove(world, e, dt);
    if (e.onGround && !prevGround) applyFallDamage(e, 1);
    if (e.inLava) {
      e.lavaT = (e.lavaT || 0) + dt;
      if (e.lavaT > 0.5) { e.lavaT = 0; this.hurt(e, 4, null, 'lava'); }
    }
    // spider climb
    if (d.canClimb && e.hitWall && target) e.vy = 2.4;
    // void
    if (e.y < -10) e.dead = true;
  },

  stepToward: function (e, tx, tz, speed, dt, world) {
    var dx = tx - e.x, dz = tz - e.z;
    var l = Math.sqrt(dx * dx + dz * dz) || 1;
    e.vx = dx / l * speed;
    e.vz = dz / l * speed;
    e.yaw = Math.atan2(dx, dz);
    // jump over obstacles
    if (e.hitWall && e.onGround) e.vy = 8.2;
    // avoid walking off high cliffs while wandering (not chasing)
  },

  tickItem: function (e, dt, world, player) {
    if (e.pickupDelay > 0) e.pickupDelay -= dt;
    e.vy -= 22 * dt;
    if (e.inWater) e.vy = Math.max(e.vy, 0.8);
    e.spin += dt * 1.5;
    physMove(world, e, dt);
    if (e.onGround) { e.vx *= 0.82; e.vz *= 0.82; }
    if (e.inLava) { e.remove = true; }
    // merge with nearby
    // pickup
    if (e.pickupDelay <= 0 && !player.dead) {
      var dx = player.x - e.x, dy = (player.y + 0.8) - e.y, dz = player.z - e.z;
      var d2 = dx * dx + dy * dy + dz * dz;
      if (d2 < 2.6) {
        // attract
        var l = Math.sqrt(d2) || 1;
        e.vx += dx / l * 14 * dt; e.vy += dy / l * 14 * dt + 1.2 * dt; e.vz += dz / l * 14 * dt;
      }
      if (d2 < 0.75) {
        if (GAME.pickupItem(e.item)) {
          SND.play('pop');
          e.remove = true;
        }
      }
    }
  },

  tickXP: function (e, dt, world, player) {
    e.vy -= 18 * dt;
    var dx = player.x - e.x, dy = (player.y + 0.6) - e.y, dz = player.z - e.z;
    var d2 = dx * dx + dy * dy + dz * dz;
    if (d2 < 16 && !player.dead) {
      var l = Math.sqrt(d2) || 1;
      e.vx = dx / l * 4.5; e.vy = dy / l * 4.5 + 0.8; e.vz = dz / l * 4.5;
      if (d2 < 0.6) {
        GAME.addXP(e.val);
        SND.play('xp');
        e.remove = true;
      }
    }
    physMove(world, e, dt);
    if (e.onGround) { e.vx *= 0.7; e.vz *= 0.7; }
  },

  tickArrow: function (e, dt, world, player) {
    if (e.stuck) {
      e.stuckT = (e.stuckT || 0) + dt;
      if (e.stuckT > 20) e.remove = true;
      // player pickup
      var pdx = player.x - e.x, pdy = player.y + 0.8 - e.y, pdz = player.z - e.z;
      if (pdx * pdx + pdy * pdy + pdz * pdz < 1) {
        if (GAME.pickupItem({ id: IT.arrow, n: 1 })) { SND.play('pop'); e.remove = true; }
      }
      return;
    }
    e.vy -= 14 * dt;
    var nx = e.x + e.vx * dt, ny = e.y + e.vy * dt, nz = e.z + e.vz * dt;
    // block hit
    if (solidAt(world.get(Math.floor(nx), Math.floor(ny), Math.floor(nz)))) {
      e.stuck = true;
      SND.play('arrow_hit', { vol: 0.6 });
      return;
    }
    e.x = nx; e.y = ny; e.z = nz;
    e.yaw = Math.atan2(e.vx, e.vz);
    // entity hit
    var targets = this.list;
    for (var i = 0; i < targets.length; i++) {
      var t = targets[i];
      if (t === e || t === e.owner || (t.type !== 'mob' && t.type !== 'bot' && t.type !== 'player')) continue;
      if (t.type === 'mob' && t.dead) continue;
      if (Math.abs(t.x - e.x) < t.w + 0.3 && Math.abs(t.z - e.z) < t.w + 0.3 && e.y > t.y && e.y < t.y + t.h) {
        this.hurt(t, e.dmg, { x: e.x - e.vx, y: e.y, z: e.z - e.vz }, 'arrow');
        if (e.owner === player && GAME) GAME.onArrowHit(t);
        e.remove = true;
        SND.play('arrow_hit');
        return;
      }
    }
    // player hit (from mobs/bots)
    if (e.owner !== player && !player.dead) {
      if (Math.abs(player.x - e.x) < 0.55 && Math.abs(player.z - e.z) < 0.55 && e.y > player.y && e.y < player.y + 1.9) {
        GAME.hurtPlayer(e.dmg, e.owner);
        e.remove = true;
      }
    }
    if (e.age > 30) e.remove = true;
  },

  tickTNT: function (e, dt, world) {
    e.vy -= 22 * dt;
    physMove(world, e, dt);
    if (e.onGround) { e.vx *= 0.8; e.vz *= 0.8; }
    e.fuse -= dt;
    e.flash = Math.sin(e.age * 18) > 0;
    if (e.fuse <= 0) this.explode(e, world);
  },

  explode: function (e, world) {
    e.remove = true;
    var r = 3.6 + Math.random() * 0.8;
    var destroyed = world.explode(e.x, e.y + 0.5, e.z, r);
    SND.play('explode');
    for (var i = 0; i < 26; i++) {
      Particles.spawn('smoke', e.x + (Math.random() - 0.5) * 3, e.y + Math.random() * 2.5, e.z + (Math.random() - 0.5) * 3, { vy: 1 + Math.random() * 2 });
      Particles.spawn('flame', e.x + (Math.random() - 0.5) * 2.5, e.y + Math.random() * 2, e.z + (Math.random() - 0.5) * 2.5, {});
    }
    // drops
    if (GAME && GAME.onExplosionDrops) GAME.onExplosionDrops(destroyed, e);
    // entity damage + knockback
    var list = this.list.slice();
    list.push(GAME.player);
    for (var j = 0; j < list.length; j++) {
      var t = list[j];
      if (!t || (t.type !== 'mob' && t.type !== 'bot' && t.type !== 'tnt' && t.type !== 'player')) continue;
      var dx = t.x - e.x, dy = (t.y + 0.5) - (e.y + 0.5), dz = t.z - e.z;
      var dist = Math.sqrt(dx * dx + dy * dy + dz * dz);
      if (dist > r * 2) continue;
      var power = 1 - dist / (r * 2);
      var dmg = Math.round(power * 18);
      if (t.type === 'player') GAME.hurtPlayer(dmg, e);
      else if (t.type === 'tnt') { t.fuse = Math.min(t.fuse, 0.2 + Math.random() * 0.3); }
      else this.hurt(t, dmg, { x: e.x, y: e.y, z: e.z }, 'explosion');
      if (t.type !== 'player' && t.type !== 'tnt') {
        var l = dist || 1;
        t.vx += dx / l * power * 12; t.vy += Math.max(0, dy / l * power * 10 + 3); t.vz += dz / l * power * 12;
      }
    }
  },

  // ---------------- spawning ----------------
  trySpawns: function (world, player) {
    if (!world || world.mode === 'creative' || !GAME || GAME.battleActive) return;
    var hostileCount = 0, passiveCount = 0;
    for (var i = 0; i < this.list.length; i++) {
      var e = this.list[i];
      if (e.type === 'mob') {
        if (MOBS[e.mob].hostile) hostileCount++;
        else passiveCount++;
      }
    }
    var diff = world.diff;
    var hostileCap = diff === 0 ? 0 : (diff === 3 ? 26 : 18);
    if (world.isNight()) hostileCap += 6;
    if (hostileCount < hostileCap) {
      for (var attempt = 0; attempt < 6; attempt++) {
        var a = Math.random() * Math.PI * 2;
        var rr = 26 + Math.random() * 26;
        var x = Math.floor(player.x + Math.cos(a) * rr);
        var z = Math.floor(player.z + Math.sin(a) * rr);
        if (x < 2 || z < 2 || x >= world.size - 2 || z >= world.size - 2) continue;
        // find a floor near the surface or in caves
        var y0 = Math.floor(player.y) + 20;
        var y1 = Math.max(6, Math.floor(player.y) - 20);
        var y = y0;
        var found = false;
        for (y = y0; y >= y1; y--) {
          if (solidAt(world.get(x, y, z)) && world.get(x, y + 1, z) === B.AIR && world.get(x, y + 2, z) === B.AIR) { found = true; break; }
        }
        if (!found) continue;
        var ly = y + 1;
        if (world.lightAt(x, ly, z) > 7) continue;
        var type = ['zombie', 'zombie', 'skeleton', 'spider', 'creeper', 'slime'][(Math.random() * 6) | 0];
        if (type === 'slime' && Math.random() < 0.5) type = 'zombie';
        var m = this.spawnMob(type, x + 0.5, ly, z + 0.5);
        m.split = 0;
        break;
      }
    }
    // passive top-ups (rare, on grass, lit)
    if (passiveCount < 10 && Math.random() < 0.35) {
      var a2 = Math.random() * Math.PI * 2, r2 = 24 + Math.random() * 30;
      var x2 = Math.floor(player.x + Math.cos(a2) * r2), z2 = Math.floor(player.z + Math.sin(a2) * r2);
      if (x2 > 2 && z2 > 2 && x2 < world.size - 2 && z2 < world.size - 2) {
        var y2 = world.getSurfaceY(x2, z2);
        if (world.get(x2, y2, z2) === B.GRASS && world.get(x2, y2 + 1, z2) === B.AIR && world.lightAt(x2, y2 + 1, z2) > 8) {
          var ptype = ['cow', 'pig', 'sheep', 'chicken'][(Math.random() * 4) | 0];
          var n = 2 + ((Math.random() * 2) | 0);
          for (var g = 0; g < n; g++) this.spawnMob(ptype, x2 + 0.5 + g * 0.8, y2 + 1, z2 + 0.5);
        }
      }
    }
  },

  ambientSounds: function (world, player) {
    var near = [];
    for (var i = 0; i < this.list.length; i++) {
      var e = this.list[i];
      if (e.type !== 'mob') continue;
      var d = Math.sqrt((e.x - player.x) * (e.x - player.x) + (e.z - player.z) * (e.z - player.z));
      if (d < 18) near.push(e);
    }
    if (near.length && Math.random() < 0.6) {
      var e2 = near[(Math.random() * near.length) | 0];
      var d2 = MOBS[e2.mob];
      if (d2.sound) SND.play(d2.sound, { vol: 0.55 });
    }
  }
};

// ---------------- particles ----------------
var Particles = {
  list: [],
  spawn: function (kind, x, y, z, opts) {
    if (this.list.length > 400) this.list.shift();
    opts = opts || {};
    var p = { kind: kind, x: x, y: y, z: z, age: 0, size: 0.12, grav: -9, drag: 0.98, maxLife: 0.8 + Math.random() * 0.5 };
    switch (kind) {
      case 'smoke': p.size = 0.16; p.grav = 1.2; p.maxLife = 0.9 + Math.random() * 0.7; break;
      case 'flame': p.size = 0.09; p.grav = 1.8; p.maxLife = 0.4 + Math.random() * 0.3; break;
      case 'heart': p.size = 0.16; p.grav = 0.4; p.maxLife = 0.8; break;
      case 'splash': p.size = 0.09; p.grav = -12; p.maxLife = 0.45; break;
      case 'bubble': p.size = 0.07; p.grav = 2.2; p.maxLife = 0.7; break;
      case 'crit': p.size = 0.14; p.grav = -4; p.maxLife = 0.5; break;
      case 'spark': p.size = 0.13; p.grav = -2; p.maxLife = 0.5; break;
    }
    p.vx = opts.vx !== undefined ? opts.vx : (Math.random() - 0.5) * (kind === 'block' ? 3.4 : 1.6);
    p.vy = opts.vy !== undefined ? opts.vy : (Math.random() * (kind === 'block' ? 3.6 : 2));
    p.vz = opts.vz !== undefined ? opts.vz : (Math.random() - 0.5) * (kind === 'block' ? 3.4 : 1.6);
    if (opts.uv) p.uv = opts.uv;
    if (opts.size) p.size = opts.size;
    this.list.push(p);
    return p;
  },
  blockBreak: function (id, x, y, z) {
    var def = BD[id];
    var tile = def.tex.all || def.tex.side || def.tex.top;
    var base = Tex.uv(tile);
    for (var i = 0; i < 10; i++) {
      // random 4x4 sub-tile
      var px = (Math.random() * 12) | 0, py = (Math.random() * 12) | 0;
      var u0 = base[0] + (base[2] - base[0]) * px / 16, v0 = base[1] + (base[3] - base[1]) * py / 16;
      var u1 = base[0] + (base[2] - base[0]) * (px + 4) / 16, v1 = base[1] + (base[3] - base[1]) * (py + 4) / 16;
      this.spawn('block', x + Math.random(), y + Math.random(), z + Math.random(), { uv: [u0, v0, u1, v1], size: 0.09 });
    }
  },
  update: function (dt, world) {
    for (var i = this.list.length - 1; i >= 0; i--) {
      var p = this.list[i];
      p.age += dt;
      if (p.age > p.maxLife) { this.list.splice(i, 1); continue; }
      p.vy += p.grav * dt;
      p.vx *= p.drag; p.vz *= p.drag;
      var nx = p.x + p.vx * dt, ny = p.y + p.vy * dt, nz = p.z + p.vz * dt;
      if (p.kind === 'block' || p.kind === 'splash') {
        if (solidAt(world.get(Math.floor(nx), Math.floor(ny), Math.floor(nz)))) {
          if (p.kind === 'splash') { this.list.splice(i, 1); continue; }
          p.vx *= 0.3; p.vz *= 0.3; p.vy = Math.abs(p.vy) * 0.3;
          ny = p.y;
        }
      }
      p.x = nx; p.y = ny; p.z = nz;
    }
  },
  draw: function (R, sun) {
    var cam = R.camState;
    if (!cam) return;
    // billboard basis
    var cy = Math.cos(cam.yaw), sy = Math.sin(cam.yaw);
    var rx = cy, rz = -sy; // right vector
    for (var i = 0; i < this.list.length; i++) {
      var p = this.list[i];
      var t = p.age / p.maxLife;
      var s = p.size * (p.kind === 'smoke' ? (0.6 + t * 0.8) : 1);
      var alpha = 1;
      var uv;
      if (p.kind === 'block') uv = p.uv;
      else if (p.kind === 'smoke') uv = Tex.uv('p_smoke');
      else if (p.kind === 'flame') uv = Tex.uv('p_flame');
      else if (p.kind === 'heart') uv = Tex.uv('p_heart');
      else if (p.kind === 'splash' || p.kind === 'bubble') uv = Tex.uv('p_splash');
      else if (p.kind === 'crit') uv = Tex.uv('p_crit');
      else if (p.kind === 'spark') uv = Tex.uv('p_spark');
      else uv = Tex.uv('p_smoke');
      var light = 1;
      if (p.kind === 'block') light = 0.75;
      var vs = [
        [p.x - rx * s, p.y - s * 0.9, p.z - rz * s], [p.x + rx * s, p.y - s * 0.9, p.z + rz * s],
        [p.x + rx * s, p.y + s, p.z + rz * s], [p.x - rx * s, p.y + s, p.z - rz * s]
      ];
      R.dynQuad(vs, uv, light, light);
    }
  }
};

window.Entities = Entities;
window.MOBS = MOBS;
window.Particles = Particles;
window.physMove = physMove;
window.GAME_REF = null;

</script>
<script>
// ============================================================
// player.js — player state: movement physics, survival stats,
// inventory, digging, placing, item & block interactions
// ============================================================
'use strict';

function Player(world) {
  this.world = world;
  this.x = world.spawn.x; this.y = world.spawn.y; this.z = world.spawn.z;
  this.vx = 0; this.vy = 0; this.vz = 0;
  this.yaw = 0; this.pitch = 0;
  this.w = 0.3; this.h = 1.8;
  this.onGround = false; this.inWater = false; this.inLava = false; this.onLadder = false;
  this.hp = 20; this.maxHp = 20;
  this.food = 20; this.foodSat = 5; this.exhaust = 0; this.foodTimer = 0; this.regenT = 0;
  this.air = 10; this.airTimer = 0;
  this.xp = 0; this.level = 0;
  this.inv = []; for (var i = 0; i < 36; i++) this.inv.push(null);
  this.armor = [null, null, null, null];
  this.sel = 0;
  this.dead = false; this.respawnT = 0;
  this.fallDist = 0; this.landVel = 0;
  this.breaking = null;
  this.swingT = 1; this.equipT = 1;
  this.hurtFlash = 0;
  this.bowCharge = -1;
  this.eatT = 0;
  this.fishing = null; // {state:'casting'|'waiting'|'bite', t, x,y,z}
  this.fly = false;
  this.spawnPoint = { x: world.spawn.x, y: world.spawn.y, z: world.spawn.z };
  this.bedSpawn = null;
  this.burnT = 0;
  this.sneaking = false; this.sprinting = false;
  this.lastSpaceT = -9;
  this.stepT = 0;
  this.distanceWalked = 0;
}

Player.prototype.eyeY = function () { return this.y + 1.62; };

Object.defineProperty(Player.prototype, 'heldItem', {
  get: function () { return this.inv[this.sel]; }
});

Player.prototype.creative = function () { return this.world.mode === 'creative'; };

// ---------------- inventory ----------------
Player.prototype.stackMax = function (id) { return idef(id).stack || 64; };

Player.prototype.give = function (id, n, dur) {
  var def = idef(id);
  var maxN = def.stack || 64; // block defs have no stack: default 64
  n = (n && !isNaN(n)) ? n : 1;
  // top up existing stacks (hotbar first)
  if (def.stack > 1) {
    for (var pass = 0; pass < 2; pass++) {
      for (var i = 0; i < 36; i++) {
        var idx = pass === 0 ? (i < 9 ? i : i) : i;
        var s = this.inv[idx];
        if (s && s.id === id && s.n < maxN) {
          var add = Math.min(n, maxN - s.n);
          s.n += add; n -= add;
          if (n <= 0) return true;
        }
      }
    }
  }
  // empty slot (hotbar first)
  for (var h = 0; h < 9; h++) if (!this.inv[h]) {
    this.inv[h] = { id: id, n: Math.min(n, maxN) };
    if (dur !== undefined) this.inv[h].dur = dur;
    n -= this.inv[h].n;
    if (n <= 0) return true;
  }
  for (var r = 9; r < 36; r++) if (!this.inv[r]) {
    this.inv[r] = { id: id, n: Math.min(n, maxN) };
    if (dur !== undefined) this.inv[r].dur = dur;
    n -= this.inv[r].n;
    if (n <= 0) return true;
  }
  return n <= 0;
};

Player.prototype.pickup = function (item) {
  if (!item || !item.n || isNaN(item.n)) return false;
  var before = item.n;
  var def = idef(item.id);
  var maxN = def.stack || 64;
  if (maxN > 1) {
    for (var i = 0; i < 36 && item.n > 0; i++) {
      var s = this.inv[i];
      if (s && s.id === item.id && s.n < maxN) {
        var add = Math.min(item.n, maxN - s.n);
        s.n += add; item.n -= add;
      }
    }
  }
  if (item.n > 0) {
    for (var j = 0; j < 36 && item.n > 0; j++) {
      if (!this.inv[j]) {
        this.inv[j] = { id: item.id, n: Math.min(item.n, maxN) };
        if (item.dur !== undefined) this.inv[j].dur = item.dur;
        item.n -= this.inv[j].n;
      }
    }
  }
  return item.n < before;
};

Player.prototype.consumeHeld = function (n) {
  if (this.creative()) return;
  var s = this.inv[this.sel];
  if (!s) return;
  s.n -= (n || 1);
  if (s.n <= 0) this.inv[this.sel] = null;
};

Player.prototype.damageHeld = function (amount) {
  if (this.creative()) return;
  var s = this.inv[this.sel];
  if (!s || s.dur === undefined) return;
  s.dur -= amount;
  if (s.dur <= 0) {
    this.inv[this.sel] = null;
    SND.play('break_glass', { vol: 0.5 });
    Particles.spawn('crit', this.x, this.eyeY() - 0.3, this.z, {});
  }
};

Player.prototype.countItem = function (key) {
  var id = iid(key), n = 0;
  for (var i = 0; i < 36; i++) if (this.inv[i] && this.inv[i].id === id) n += this.inv[i].n;
  return n;
};

Player.prototype.consumeItems = function (list) {
  // list: [[key, n], ...]
  for (var i = 0; i < list.length; i++) {
    var need = list[i][1];
    var id = iid(list[i][0]);
    for (var j = 0; j < 36 && need > 0; j++) {
      var s = this.inv[j];
      if (s && s.id === id) {
        var take = Math.min(need, s.n);
        s.n -= take; need -= take;
        if (s.n <= 0) this.inv[j] = null;
      }
    }
  }
};

Player.prototype.canCraft = function (rec) {
  for (var i = 0; i < rec.ing.length; i++) {
    if (this.countItem(rec.ing[i][0]) < rec.ing[i][1]) return false;
  }
  return true;
};

Player.prototype.armorPoints = function () {
  var p = 0;
  for (var i = 0; i < 4; i++) if (this.armor[i]) p += idef(this.armor[i].id).armor || 0;
  return p;
};

// ---------------- xp ----------------
Player.prototype.xpForLevel = function (lv) { return 7 + lv * 2; };
Player.prototype.addXP = function (n) {
  this.xp += n;
  while (this.xp >= this.xpForLevel(this.level)) {
    this.xp -= this.xpForLevel(this.level);
    this.level++;
    SND.play('levelup');
  }
};
Player.prototype.xpProgress = function () { return this.xp / this.xpForLevel(this.level); };

// ---------------- survival ----------------
Player.prototype.hurt = function (dmg, src, cause) {
  if (this.dead || this.creative()) return;
  if (this.hurtFlash > 0.35) return;
  if (dmg <= 0) return;
  // armor
  var pts = this.armorPoints();
  if (cause !== 'starve' && cause !== 'drown' && cause !== 'void') {
    dmg = Math.max(1, Math.round(dmg * (1 - Math.min(0.8, pts * 0.04))));
    // armor durability
    for (var i = 0; i < 4; i++) {
      var a = this.armor[i];
      if (a && a.dur !== undefined) {
        a.dur--;
        if (a.dur <= 0) { this.armor[i] = null; SND.play('break_glass', { vol: 0.4 }); }
      }
    }
  }
  this.hp -= dmg;
  this.hurtFlash = 0.6;
  this.exhaust += 0.3;
  SND.play('hurt');
  if (src) {
    var dx = this.x - src.x, dz = this.z - src.z;
    var l = Math.sqrt(dx * dx + dz * dz) || 1;
    this.vx += dx / l * 7; this.vz += dz / l * 7; this.vy = Math.max(this.vy, 4.5);
  }
  if (this.hp <= 0) this.die(src);
};

Player.prototype.die = function (src) {
  if (this.dead) return;
  this.dead = true;
  this.respawnT = 3;
  this.hp = 0;
  SND.play('die');
  this.world.stats.deaths++;
  if (GAME && GAME.onPlayerDied) GAME.onPlayerDied(src);
  // drop inventory
  if (!this.creative()) {
    for (var i = 0; i < 36; i++) {
      if (this.inv[i]) {
        Entities.spawnItem(this.inv[i], this.x, this.y + 0.8, this.z);
        this.inv[i] = null;
      }
    }
    for (var a = 0; a < 4; a++) {
      if (this.armor[a]) {
        Entities.spawnItem(this.armor[a], this.x, this.y + 0.8, this.z);
        this.armor[a] = null;
      }
    }
  }
};

Player.prototype.respawn = function () {
  var sp = this.bedSpawn || this.spawnPoint;
  this.x = sp.x; this.y = sp.y; this.z = sp.z;
  this.vx = this.vy = this.vz = 0;
  this.hp = 20; this.food = 20; this.foodSat = 5; this.air = 10;
  this.dead = false; this.hurtFlash = 0; this.burnT = 0;
  this.fallDist = 0;
  // find safe ground
  var wy = this.world.getSurfaceY(Math.floor(this.x), Math.floor(this.z));
  if (this.world.get(Math.floor(this.x), wy, Math.floor(this.z)) !== B.BEDROCK) this.y = wy + 0.2;
};

Player.prototype.tick = function (dt, input, world) {
  if (this.dead) {
    this.respawnT -= dt;
    return;
  }
  this.hurtFlash = Math.max(0, this.hurtFlash - dt);
  this.swingT = Math.min(1, this.swingT + dt * 3.2);
  this.equipT = Math.min(1, this.equipT + dt * 3.5);
  if (this.bowCharge >= 0) this.bowCharge = Math.min(1, this.bowCharge + dt * 1.25);

  var creative = this.creative();
  var fly = this.fly && creative;

  // ------- movement -------
  var speed = 4.3;
  this.sprinting = input.sprint && input.fwd && (this.food > 6 || creative) && !this.sneaking;
  if (this.sprinting) speed = 5.7;
  if (this.sneaking) speed = 1.35;
  if (this.eatT > 0) speed *= 0.4;
  if (this.bowCharge >= 0.05) speed *= 0.35;
  if (this.inWater) speed *= 0.55;
  if (fly) speed = this.sprinting ? 11 : 7;

  var cy = Math.cos(this.yaw), sy = Math.sin(this.yaw);
  var mx = 0, mz = 0;
  if (input.fwd) { mx += -sy; mz += -cy; }
  if (input.back) { mx += sy; mz += cy; }
  if (input.left) { mx += -cy; mz += sy; }
  if (input.right) { mx += cy; mz += -sy; }
  var ml = Math.sqrt(mx * mx + mz * mz);
  if (ml > 0) { mx /= ml; mz /= ml; }
  var accel = this.onGround || fly ? 42 : 12;
  this.vx += (mx * speed - this.vx) * Math.min(1, accel * dt);
  this.vz += (mz * speed - this.vz) * Math.min(1, accel * dt);

  if (fly) {
    this.vy = 0;
    if (input.jump) this.vy = 7;
    if (input.sneak) this.vy = -7;
  } else if (this.inWater) {
    this.vy -= 10 * dt;
    this.vy = Math.max(this.vy, -2.2);
    if (input.jump) this.vy = Math.min(this.vy + 22 * dt, 3.1);
  } else if (this.onLadder) {
    this.climbUp = input.fwd || input.jump;
    this.vy = this.climbUp ? 2.4 : (input.sneak ? 0 : -1.8);
    if (input.jump) this.vy = 2.4;
  } else {
    this.vy -= 27 * dt;
    if (this.vy < -56) this.vy = -56;
    if (input.jump && this.onGround) {
      this.vy = 8.4;
      this.exhaust += this.sprinting ? 0.2 : 0.05;
    }
  }

  var prevGround = this.onGround;
  var prevX = this.x, prevZ = this.z;
  physMove(world, this, dt);
  var moved = Math.sqrt((this.x - prevX) * (this.x - prevX) + (this.z - prevZ) * (this.z - prevZ));
  world.stats.distance += moved;

  // fall damage
  if (this.onGround && !prevGround && !fly) {
    var d = this.landVel - 3.2;
    this.landVel = 0;
    if (d > 0.5 && !this.inWater) this.hurt(Math.round(d), null, 'fall');
  }

  // step sounds
  if (this.onGround && moved > 0.01) {
    this.stepT -= moved;
    if (this.stepT <= 0) {
      this.stepT = this.sprinting ? 1.9 : 2.2;
      var below = world.get(Math.floor(this.x), Math.floor(this.y - 0.4), Math.floor(this.z));
      var snd = BD[below].sound || 'stone';
      SND.play('step_' + (snd === 'wood' ? 'wood' : snd === 'grass' ? 'grass' : snd === 'sand' ? 'sand' : snd === 'dirt' ? 'dirt' : 'stone'), { vol: 0.28 });
    }
  }

  if (!creative) {
    // ------- oxygen -------
    var headBlock = world.get(Math.floor(this.x), Math.floor(this.eyeY()), Math.floor(this.z));
    if (headBlock === B.WATER) {
      this.airTimer += dt;
      if (this.airTimer > 1) {
        this.airTimer = 0;
        this.air--;
        if (this.air < 0) { this.air = 0; this.hurt(2, null, 'drown'); }
      }
      if (Math.random() < dt * 6) Particles.spawn('bubble', this.x, this.eyeY() + 0.2, this.z, { vy: 1 });
    } else {
      this.air = 10; this.airTimer = 0;
    }
    // ------- lava / fire -------
    if (this.inLava) {
      this.lavaT = (this.lavaT || 0) + dt;
      if (this.lavaT > 0.4) { this.lavaT = 0; this.hurt(4, null, 'lava'); }
      this.burnT = 3.5;
    }
    if (this.burnT > 0) {
      this.burnT -= dt;
      this.burnTick = (this.burnTick || 0) + dt;
      if (this.burnTick > 1) { this.burnTick = 0; this.hurt(1, null, 'fire'); }
      if (Math.random() < dt * 10) Particles.spawn('flame', this.x + (Math.random() - 0.5) * 0.5, this.y + Math.random() * 1.6, this.z + (Math.random() - 0.5) * 0.5, {});
    }
    // fire block contact
    var feetBlock = world.get(Math.floor(this.x), Math.floor(this.y + 0.2), Math.floor(this.z));
    if (feetBlock === B.FIRE) this.burnT = Math.max(this.burnT, 2.5);
    // ------- cactus -------
    var bx = Math.floor(this.x), by = Math.floor(this.y), bz = Math.floor(this.z);
    var cact = false;
    for (var cx2 = bx - 1; cx2 <= bx + 1 && !cact; cx2++) for (var cz2 = bz - 1; cz2 <= bz + 1 && !cact; cz2++) for (var cy2 = by; cy2 <= by + 1 && !cact; cy2++) {
      if (world.get(cx2, cy2, cz2) === B.CACTUS) {
        if (Math.abs(this.x - (cx2 + 0.5)) < 0.85 && Math.abs(this.z - (cz2 + 0.5)) < 0.85 && cy2 <= this.y + 1.8) cact = true;
      }
    }
    if (cact) {
      this.cactT = (this.cactT || 0) + dt;
      if (this.cactT > 0.6) { this.cactT = 0; this.hurt(1, null, 'cactus'); }
    }
    // ------- suffocation -------
    if (BD[world.get(Math.floor(this.x), Math.floor(this.eyeY()), Math.floor(this.z))].opaque) {
      this.suffT = (this.suffT || 0) + dt;
      if (this.suffT > 0.5) { this.suffT = 0; this.hurt(1, null, 'suffocate'); }
    }
    // ------- hunger -------
    this.exhaust += dt * (this.sprinting ? 0.35 : 0.02);
    if (this.exhaust >= 4) {
      this.exhaust -= 4;
      if (this.foodSat > 0) this.foodSat--;
      else if (this.food > 0) this.food--;
    }
    if (this.food >= 18 && this.hp < 20) {
      this.regenT += dt;
      if (this.regenT > 4) { this.regenT = 0; this.hp = Math.min(20, this.hp + 1); this.exhaust += 1.5; }
    } else if (this.food <= 0) {
      this.regenT += dt;
      if (this.regenT > 4) {
        this.regenT = 0;
        if (this.hp > (world.diff >= 3 ? 0 : world.diff === 1 ? 10 : 1)) this.hurt(1, null, 'starve');
      }
    }
  } else {
    this.hp = 20; this.food = 20;
  }

  // ------- void -------
  if (this.y < -12) this.hurt(4, null, 'void');

  // ------- eating -------
  if (this.eatT > 0 && this.eating) {
    this.eatT -= dt;
    if (Math.random() < dt * 7) SND.play('eat', { vol: 0.4 });
    if (this.eatT <= 0) this.finishEating();
  }

  // ------- fishing -------
  if (this.fishing) this.tickFishing(dt);

  // double-space fly toggle (creative)
  if (creative && input.jumpPressed) {
    if (this.ageNow - this.lastSpaceT < 0.3) { this.fly = !this.fly; this.vy = 0; }
    this.lastSpaceT = this.ageNow;
  }
  this.ageNow = (this.ageNow || 0) + dt;
};

Player.prototype.tickFishing = function (dt) {
  var f = this.fishing;
  if (!f) return;
  if (f.state === 'waiting') {
    f.t -= dt;
    if (f.t <= 0) {
      f.state = 'bite';
      f.biteT = 1.1;
      SND.play('fish_bite');
      if (GAME && GAME.message) GAME.message('Something is biting!');
    }
  } else if (f.state === 'bite') {
    f.biteT -= dt;
    if (Math.random() < dt * 12) Particles.spawn('splash', f.x, f.y + 0.2, f.z, { vy: 2 });
    if (f.biteT <= 0) this.fishing = null; // missed it
  }
};

// ---------------- target raycast ----------------
Player.prototype.dir = function () {
  var cp = Math.cos(this.pitch), sp = Math.sin(this.pitch);
  var cy = Math.cos(this.yaw), sy = Math.sin(this.yaw);
  return [-sy * cp, -sp, -cy * cp];
};

Player.prototype.targetBlock = function (world, fluid) {
  var d = this.dir();
  return world.raycast(this.x, this.eyeY(), this.z, d[0], d[1], d[2], 4.6, fluid);
};

Player.prototype.targetEntity = function () {
  var d = this.dir();
  var ox = this.x, oy = this.eyeY(), oz = this.z;
  var best = null, bestT = 3.4;
  var list = Entities.list;
  for (var i = 0; i < list.length; i++) {
    var e = list[i];
    if (e.type !== 'mob' && e.type !== 'bot') continue;
    if (e.dead) continue;
    // ray vs entity AABB
    var minx = e.x - e.w - 0.15, maxx = e.x + e.w + 0.15;
    var miny = e.y, maxy = e.y + e.h;
    var minz = e.z - e.w - 0.15, maxz = e.z + e.w + 0.15;
    var t = rayBox(ox, oy, oz, d[0], d[1], d[2], minx, miny, minz, maxx, maxy, maxz);
    if (t !== null && t < bestT) { bestT = t; best = e; }
  }
  return best;
};

function rayBox(ox, oy, oz, dx, dy, dz, minx, miny, minz, maxx, maxy, maxz) {
  var tmin = -Infinity, tmax = Infinity;
  var p = [ox, oy, oz], d = [dx, dy, dz], mn = [minx, miny, minz], mx = [maxx, maxy, maxz];
  for (var i = 0; i < 3; i++) {
    if (Math.abs(d[i]) < 1e-9) {
      if (p[i] < mn[i] || p[i] > mx[i]) return null;
    } else {
      var t1 = (mn[i] - p[i]) / d[i], t2 = (mx[i] - p[i]) / d[i];
      if (t1 > t2) { var tmp = t1; t1 = t2; t2 = tmp; }
      tmin = Math.max(tmin, t1); tmax = Math.min(tmax, t2);
      if (tmin > tmax) return null;
    }
  }
  return tmin >= 0 ? tmin : (tmax >= 0 ? 0 : null);
}

// ---------------- digging ----------------
Player.prototype.digSpeed = function (def) {
  var s = this.inv[this.sel];
  var mult = 1;
  if (s) {
    var sd = idef(s.id);
    if (sd.tool && sd.tool === def.tool) mult = sd.speed;
    if (sd.tool === 'sword' && def.sound === 'grass' && def.cross) mult = 5; // swords cut plants fast-ish
    if (sd.tool === 'shears' && (def.key === 'LEAVES' || def.key === 'LEAVES_BIRCH' || def.key === 'LEAVES_SPRUCE' || def.key === 'LEAVES_JUNGLE' || def.key === 'WOOL_WHITE')) mult = 12;
  }
  if (this.inWater) mult *= 0.4;
  if (!this.onGround) mult *= 0.4;
  if (this.creative()) mult = 1000;
  var canHarvest = !def.needsTool || (s && idef(s.id).tool === def.tool && idef(s.id).tier >= def.needsTool);
  if (!canHarvest) mult = Math.min(mult, 1) / 3.3;
  return mult;
};

Player.prototype.canHarvest = function (def) {
  if (!def.needsTool) return true;
  var s = this.inv[this.sel];
  return !!(s && idef(s.id).tool === def.tool && idef(s.id).tier >= def.needsTool);
};

Player.prototype.tickDig = function (dt, world, target) {
  if (!target || this.dead) { this.breaking = null; return; }
  var def = BD[target.id];
  if (def.hard < 0) { this.breaking = null; return; }
  if (!this.breaking || this.breaking.x !== target.x || this.breaking.y !== target.y || this.breaking.z !== target.z) {
    this.breaking = { x: target.x, y: target.y, z: target.z, prog: 0, time: def.hard / this.digSpeed(def) };
  }
  var b = this.breaking;
  b.time = def.hard / this.digSpeed(def);
  b.prog += dt / b.time;
  this.digSndT = (this.digSndT || 0) - dt;
  if (this.digSndT <= 0) {
    this.digSndT = 0.22;
    SND.play('dig_' + def.sound, { vol: 0.45 });
  }
  if (b.prog >= 1) {
    this.breakBlock(world, target, def);
    this.breaking = null;
  }
};

Player.prototype.breakBlock = function (world, target, def) {
  var x = target.x, y = target.y, z = target.z;
  var meta = world.getMeta(x, y, z);
  Particles.blockBreak(target.id, x, y, z);
  SND.play(def.sound === 'glass' ? 'break_glass' : 'dig_' + def.sound, { vol: 0.7 });
  // special: door upper/lower pair
  if (def.special === 'door') {
    var other = target.id === B.DOOR_U ? world.get(x, y - 1, z) : world.get(x, y + 1, z);
    if (other === B.DOOR_U || other === B.DOOR_L) world.set(x, other === B.DOOR_U ? y + 1 : y - 1, z, B.AIR);
  }
  if (def.special === 'bed') {
    var otherB = target.id === B.BED_HEAD ? world.get(x, y, z + 1) : world.get(x, y, z - 1);
    // remove partner by scanning neighbors
    for (var dx = -1; dx <= 1; dx++) for (var dz = -1; dz <= 1; dz++) {
      if (!dx && !dz) continue;
      var nb = world.get(x + dx, y, z + dz);
      if (nb === B.BED_HEAD || nb === B.BED_FOOT) world.set(x + dx, y, z + dz, B.AIR);
    }
  }
  // drops
  if (!this.creative() && this.canHarvest(def)) {
    var drops = [];
    if (typeof def.drops === 'function') drops = def.drops(Math.random, meta);
    else drops = [{ id: def.key, n: 1 }];
    // shears collect leaves whole
    var s = this.inv[this.sel];
    if (s && idef(s.id).tool === 'shears' && def.cutout && !def.cross && def.key.indexOf('LEAVES') === 0) {
      drops = [{ id: def.key, n: 1 }];
    }
    for (var i = 0; i < drops.length; i++) {
      if (drops[i].id === -1 || drops[i].n <= 0) continue;
      var idNum = iid(drops[i].id);
      if (idNum < 0) continue;
      var ddef = idef(idNum);
      var dur = undefined;
      if (ddef.dur) dur = ddef.dur;
      Entities.spawnItem({ id: idNum, n: drops[i].n, dur: dur }, x + 0.5, y + 0.3, z + 0.5);
    }
    // grass drops seeds
    if (target.id === B.TALLGRASS && Math.random() < 0.3) { }
  }
  world.set(x, y, z, B.AIR);
  world.stats.mined++;
  this.exhaust += 0.03;
  if (s && idef(s.id).tool) this.damageHeld(1);
  if (GAME && GAME.onBlockMined) GAME.onBlockMined(target.id);
};

// ---------------- placement & use ----------------
function facing4(yaw) {
  // direction the player faces: 0:+Z 1:-X 2:-Z 3:+X
  var d = ((yaw / (Math.PI / 2)) % 4 + 4) % 4;
  return [0, 1, 2, 3][Math.round(d) % 4];
}

Player.prototype.placeBlock = function (world, target) {
  var s = this.inv[this.sel];
  if (!s) return false;
  var id = s.id;
  // items that place blocks
  if (s.id === IT.door_item) id = B.DOOR_L;
  else if (s.id === IT.bed_item) id = B.BED_FOOT;
  else if (s.id === IT.sign_item) id = B.SIGN;
  else if (s.id >= 256) return false; // not a block
  var def = BD[id];
  var x = target.x + target.fx, y = target.y + target.fy, z = target.z + target.fz;
  // replaceable target (tall grass etc): place into it
  var tid = world.get(target.x, target.y, target.z);
  if (BD[tid].replaceable && !BD[tid].liquid) { x = target.x; y = target.y; z = target.z; }
  if (!world.in(x, y, z)) return false;
  var cur = world.get(x, y, z);
  if (cur !== B.AIR && !BD[cur].replaceable) return false;

  var meta = null;
  // placement rules
  if (id === B.TORCH || id === B.RS_TORCH) {
    meta = { f: 0 };
    // wall torch if placing against a side face
    if (target.fx !== 0) meta.wall = target.fx > 0 ? 1 : 3;
    else if (target.fz !== 0) meta.wall = target.fz > 0 ? 0 : 2;
    var downB = world.get(x, y - 1, z);
    if (!solidAt(downB) && meta.wall === undefined) return false; // needs support
  } else if (id === B.LADDER) {
    if (target.fy !== -1) {
      // must attach to a wall: use the face we clicked
      if (target.fx === 0 && target.fz === 0) return false;
      // f = direction from ladder cell toward the supporting wall
      meta = { f: target.fx > 0 ? 1 : target.fx < 0 ? 3 : target.fz > 0 ? 2 : 0 };
      // ladder hangs on the block BEHIND the placed position
      var back = world.get(x - target.fx, y, z - target.fz);
      if (!solidAt(back)) return false;
    } else return false;
  } else if (id === B.CHEST || id === B.FURNACE || id === B.CRAFTING || id === B.FURNACE_LIT) {
    meta = { f: facing4(this.yaw) };
  } else if (id === B.STAIR_PLANK || id === B.STAIR_COBBLE) {
    meta = { f: facing4(this.yaw) };
  } else if (id === B.DOOR_L) {
    // needs 2 blocks of air
    if (world.get(x, y + 1, z) !== B.AIR) return false;
    meta = { f: facing4(this.yaw) };
  } else if (id === B.BED_FOOT) {
    // two blocks along the facing
    var bf = facing4(this.yaw);
    var ox2 = [0, -1, 0, 1][bf], oz2 = [1, 0, -1, 0][bf];
    if (world.get(x + ox2, y, z + oz2) !== B.AIR) return false;
    meta = { f: bf };
  } else if (id === B.SIGN) {
    meta = { f: facing4(this.yaw) };
    if (target.fy === 0 && (target.fx !== 0 || target.fz !== 0)) {
      // wall sign: attaches to clicked block
      meta.wall = true;
    }
  } else if (id === B.SAPLING || id === B.WHEAT) {
    if (id === B.SAPLING) {
      var below2 = world.get(x, y - 1, z);
      if (below2 !== B.GRASS && below2 !== B.DIRT) return false;
    }
  }
  // support checks
  if (def.cross && !meta) {
    var below3 = world.get(x, y - 1, z);
    if (!solidAt(below3)) return false;
  }

  // collision with entities?
  if (def.solid) {
    if (this.aabbIntersectsBlock(x, y, z)) return false;
    for (var i = 0; i < Entities.list.length; i++) {
      var e = Entities.list[i];
      if (e.type === 'mob' || e.type === 'bot') {
        if (Math.abs(e.x - (x + 0.5)) < e.w + 0.5 && Math.abs(e.z - (z + 0.5)) < e.w + 0.5 && e.y < y + 1 && e.y + e.h > y) return false;
      }
    }
  }

  world.set(x, y, z, id, meta ? { meta: meta } : undefined);
  if (id === B.DOOR_L) {
    world.set(x, y + 1, z, B.DOOR_U, { meta: { f: meta.f } });
  }
  if (id === B.BED_FOOT) {
    var bof = meta.f;
    var box2 = [0, -1, 0, 1][bof], boz2 = [1, 0, -1, 0][bof];
    world.set(x + box2, y, z + boz2, B.BED_HEAD, { meta: { f: bof } });
  }
  if (id === B.SIGN) {
    world.be[x + ',' + y + ',' + z] = { type: 'sign', text: ['', '', '', ''], face: meta.f };
    if (GAME && GAME.onSignPlaced) GAME.onSignPlaced(x, y, z);
  }
  SND.play('place');
  world.stats.placed++;
  this.consumeHeld(1);
  this.swingT = 0;
  return true;
};

Player.prototype.aabbIntersectsBlock = function (bx, by, bz) {
  return this.x + this.w > bx && this.x - this.w < bx + 1 &&
    this.y + this.h > by && this.y < by + 1 &&
    this.z + this.w > bz && this.z - this.w < bz + 1;
};

// right-click on a block: interactions. returns true if handled
Player.prototype.interact = function (world, target) {
  var id = target.id;
  var x = target.x, y = target.y, z = target.z;
  var key = x + ',' + y + ',' + z;
  var held = this.inv[this.sel];
  var heldDef = held ? idef(held.id) : null;

  if (id === B.DOOR_L || id === B.DOOR_U) {
    var m = world.getMeta(x, y, z) || { f: 0 };
    m.open = !m.open;
    world.set(x, y, z, id, { meta: m });
    var other = id === B.DOOR_L ? B.DOOR_U : B.DOOR_L;
    var oy = id === B.DOOR_L ? y + 1 : y - 1;
    if (world.get(x, oy, z) === other) {
      var m2 = world.getMeta(x, oy, z) || { f: m.f };
      m2.open = m.open;
      world.set(x, oy, z, other, { meta: m2 });
    }
    SND.play('door');
    return true;
  }
  if (id === B.CHEST) {
    world.rollLootAt(x, y, z);
    if (GAME && GAME.openChest) GAME.openChest(x, y, z);
    SND.play('chest');
    return true;
  }
  if (id === B.FURNACE || id === B.FURNACE_LIT) {
    if (GAME && GAME.openFurnace) GAME.openFurnace(x, y, z);
    return true;
  }
  if (id === B.CRAFTING) {
    if (GAME && GAME.openCrafting) GAME.openCrafting();
    return true;
  }
  if (id === B.BED_FOOT || id === B.BED_HEAD) {
    if (world.isNight()) {
      if (GAME && GAME.sleep) GAME.sleep(this, x, y, z);
    } else {
      if (GAME && GAME.message) GAME.message('You can only sleep at night');
    }
    return true;
  }
  if (id === B.CAKE) {
    var cm = world.getMeta(x, y, z) || { eaten: 0 };
    cm.eaten++;
    this.food = Math.min(20, this.food + 1);
    SND.play('eat');
    if (cm.eaten >= 6) world.set(x, y, z, B.AIR);
    else world.set(x, y, z, B.CAKE, { meta: cm });
    return true;
  }
  if (id === B.LEVER) {
    var lm = world.getMeta(x, y, z) || { on: false };
    lm.on = !lm.on;
    world.set(x, y, z, B.LEVER, { meta: lm });
    SND.play('click2');
    return true;
  }
  if (id === B.TNT && heldDef && heldDef.key === 'flintsteel') {
    world.set(x, y, z, B.AIR);
    Entities.spawnTNT(x, y, z, 4);
    this.damageHeld(1);
    return true;
  }
  // hoe -> farmland
  if (heldDef && heldDef.tool === 'hoe' && (id === B.GRASS || id === B.DIRT) && world.get(x, y + 1, z) === B.AIR) {
    world.set(x, y, z, B.FARMLAND, { meta: {} });
    SND.play('dig_dirt');
    this.damageHeld(1);
    return true;
  }
  // seeds
  if (held && held.id === IT.seeds && id === B.FARMLAND && target.fy === 1) {
    if (world.get(x, y + 1, z) === B.AIR) {
      world.set(x, y + 1, z, B.WHEAT, { meta: { stage: 0 } });
      this.consumeHeld(1);
      SND.play('place');
    }
    return true;
  }
  // bonemeal
  if (held && held.id === IT.bonemeal) {
    if (id === B.WHEAT) {
      var wm = world.getMeta(x, y, z) || { stage: 0 };
      wm.stage = Math.min(3, wm.stage + 1 + ((Math.random() * 2) | 0));
      world.set(x, y, z, B.WHEAT, { meta: wm });
      this.consumeHeld(1);
      for (var p = 0; p < 6; p++) Particles.spawn('spark', x + Math.random(), y + Math.random(), z + Math.random(), {});
      return true;
    }
    if (id === B.SAPLING) {
      world.growTree(x, y, z, 'oak');
      this.consumeHeld(1);
      return true;
    }
  }
  // buckets
  if (held && held.id === IT.bucket) {
    var liq = world.raycast(this.x, this.eyeY(), this.z, this.dir()[0], this.dir()[1], this.dir()[2], 4.6, true);
    if (liq && (liq.id === B.WATER || liq.id === B.LAVA)) {
      var newId = liq.id === B.WATER ? IT.water_bucket : IT.lava_bucket;
      world.set(liq.x, liq.y, liq.z, B.AIR);
      this.inv[this.sel] = { id: newId, n: 1 };
      SND.play('splash', { vol: 0.5 });
      return true;
    }
  }
  if (held && (held.id === IT.water_bucket || held.id === IT.lava_bucket)) {
    var px = target.x + target.fx, py = target.y + target.fy, pz = target.z + target.fz;
    if (world.get(px, py, pz) === B.AIR || BD[world.get(px, py, pz)].replaceable) {
      world.set(px, py, pz, held.id === IT.water_bucket ? B.WATER : B.LAVA);
      this.inv[this.sel] = { id: IT.bucket, n: 1 };
      SND.play('splash', { vol: 0.6 });
      return true;
    }
  }
  // flint & steel: light fire
  if (heldDef && heldDef.key === 'flintsteel') {
    var fx = target.x + target.fx, fy = target.y + target.fy, fz = target.z + target.fz;
    if (world.get(fx, fy, fz) === B.AIR) {
      world.set(fx, fy, fz, B.FIRE);
      this.damageHeld(1);
      SND.play('click');
      return true;
    }
  }
  return false;
};

// use held item (RMB with no block interaction)
Player.prototype.useHeld = function (world, input) {
  var s = this.inv[this.sel];
  if (!s) return false;
  var def = idef(s.id);

  // food
  if (def.food && this.food < 20 && !this.creative()) {
    this.eatT = 1.5;
    this.eating = s;
    SND.play('eat');
    return true;
  }
  if (def.food && this.creative()) return true;

  // bow
  if (def.key === 'bow') {
    if (this.creative() || this.countItem('arrow') > 0) {
      this.bowCharge = 0;
      return true;
    }
    return false;
  }

  // fishing rod
  if (def.key === 'fishing_rod') {
    if (!this.fishing) {
      this.fishing = { state: 'waiting', t: 3 + Math.random() * 9, biteT: 0 };
      SND.play('cast');
      var d = this.dir();
      this.fishing.x = this.x + d[0] * 6; this.fishing.y = this.eyeY() - 1; this.fishing.z = this.z + d[2] * 6;
    } else if (this.fishing.state === 'bite') {
      this.fishing = null;
      this.give(IT.fish_raw, 1);
      SND.play('pop');
      this.exhaust += 0.3;
      if (GAME && GAME.onFishCaught) GAME.onFishCaught();
      this.damageHeld(1);
    } else {
      this.fishing = null;
      SND.play('cast');
    }
    return true;
  }
  // egg throw
  if (def.key === 'egg') {
    var d2 = this.dir();
    this.consumeHeld(1);
    // simple: egg breaks, 1/8 chance chicken
    if (Math.random() < 0.125) Entities.spawnMob('chicken', this.x + d2[0] * 2, this.y + 1, this.z + d2[2] * 2);
    SND.play('break_glass', { vol: 0.4 });
    return true;
  }
  return false;
};

Player.prototype.finishEating = function () {
  var s = this.eating;
  if (!s) return;
  var def = idef(s.id);
  this.food = Math.min(20, this.food + def.food);
  this.foodSat = Math.min(this.food, this.foodSat + def.food * 0.6);
  if (def.key === 'golden_apple') this.hp = Math.min(20, this.hp + 4);
  if (def.key === 'rotten_flesh' && Math.random() < 0.8) { this.hurt(2, null, 'starve'); }
  this.eating = null;
  this.eatT = 0;
  this.consumeHeld(1);
  SND.play('burp');
  if (GAME && GAME.onAte) GAME.onAte(def.key);
};

Player.prototype.releaseBow = function (world) {
  if (this.bowCharge < 0) return;
  var charge = this.bowCharge;
  this.bowCharge = -1;
  if (charge < 0.15) return;
  if (!this.creative()) {
    if (this.countItem('arrow') <= 0) return;
    this.consumeItems([['arrow', 1]]);
  }
  var d = this.dir();
  var sp = 10 + charge * 16;
  Entities.spawnArrow(this.x, this.eyeY() - 0.1, this.z, d[0], d[1], d[2], sp, this, Math.round(2 + charge * 4));
  this.damageHeld(1);
  this.swingT = 0;
};

Player.prototype.attackEntity = function (world) {
  var e = this.targetEntity();
  this.swingT = 0;
  if (!e) return false;
  var s = this.inv[this.sel];
  var dmg = 1;
  if (s) {
    var def = idef(s.id);
    dmg = def.dmg || 1;
  }
  var crit = this.fallDist > 0.2 && !this.onGround && !this.inWater;
  if (crit) dmg = Math.round(dmg * 1.5);
  Entities.hurt(e, dmg, this, 'melee');
  if (crit) for (var i = 0; i < 4; i++) Particles.spawn('crit', e.x, e.y + e.h * 0.7, e.z, {});
  if (s && idef(s.id).tool) this.damageHeld(1);
  this.exhaust += 0.3;
  SND.play('hurt', { vol: 0.35 });
  if (GAME && GAME.onAttack) GAME.onAttack(e, dmg, crit);
  return true;
};

// ---------------- serialize ----------------
Player.prototype.serialize = function () {
  return {
    x: this.x, y: this.y, z: this.z, yaw: this.yaw, pitch: this.pitch,
    hp: this.hp, food: this.food, foodSat: this.foodSat, xp: this.xp, level: this.level,
    inv: this.inv, armor: this.armor, sel: this.sel,
    spawn: this.spawnPoint, bed: this.bedSpawn
  };
};

Player.prototype.load = function (d) {
  this.x = d.x; this.y = d.y; this.z = d.z;
  this.yaw = d.yaw || 0; this.pitch = d.pitch || 0;
  this.hp = d.hp; this.food = d.food; this.foodSat = d.foodSat || 5;
  this.xp = d.xp || 0; this.level = d.level || 0;
  this.inv = d.inv || this.inv;
  this.armor = d.armor || this.armor;
  this.sel = d.sel || 0;
  if (d.spawn) this.spawnPoint = d.spawn;
  this.bedSpawn = d.bed || null;
};

window.Player = Player;

</script>
<script>
// ============================================================
// ui.js — UI framework + gameplay screens:
// LCE-style tabbed crafting book, inventory, chest, furnace,
// creative palette, sign editor
// ============================================================
'use strict';

var UI = {
  stack: [],
  mx: 640, my: 360,
  heldStack: null,      // item on cursor
  ctx: null,
  clickAnim: 0,
  tooltip: null,
  tooltipT: 0,

  init: function (ctx) { this.ctx = ctx; },

  active: function () { return this.stack.length > 0; },
  blocksGame: function () {
    var t = this.stack[this.stack.length - 1];
    return t && t.blocksGame !== false;
  },

  push: function (s) {
    this.stack.push(s);
    // gameplay screens release the pointer for the cursor
    if (s.blocksGame === false || this.stack.length === 1) {
      if (document.exitPointerLock) document.exitPointerLock();
    }
    SND.play('click2', { vol: 0.5 });
  },
  pop: function () {
    var s = this.stack.pop();
    if (s && s.onClose) s.onClose();
    if (!this.stack.length) {
      this.returnHeld();
      // re-lock the mouse when returning to gameplay
      if (GAME && GAME.state === 'game' && !GAME.player.dead) {
        var c = document.getElementById('game');
        try { c && c.requestPointerLock && c.requestPointerLock(); } catch (e) { }
      }
    }
    SND.play('back', { vol: 0.5 });
  },
  clear: function () { this.stack = []; this.returnHeld(); },
  closeAll: function () { while (this.stack.length) this.pop(); },

  returnHeld: function () {
    if (this.heldStack && GAME && GAME.player) {
      if (!GAME.player.pickup(this.heldStack)) {
        Entities.spawnItem(this.heldStack, GAME.player.x, GAME.player.y + 1, GAME.player.z);
      }
    }
    this.heldStack = null;
  },

  // ---------------- input ----------------
  onMouseMove: function (x, y) { this.mx = x; this.my = y; },

  onClick: function (btn) {
    var s = this.stack[this.stack.length - 1];
    if (!s) return;
    if (s.onClick) s.onClick(this.mx, this.my, btn);
  },

  onWheel: function (d) {
    var s = this.stack[this.stack.length - 1];
    if (s && s.onWheel) s.onWheel(d);
  },

  onKey: function (k, ev) {
    var s = this.stack[this.stack.length - 1];
    if (s && s.onKey) { if (s.onKey(k, ev)) return true; }
    if (k === 'Escape') { this.pop(); return true; }
    return false;
  },

  update: function (dt) {
    this.clickAnim = Math.max(0, this.clickAnim - dt);
    this.tooltipT = Math.max(0, this.tooltipT - dt);
    var s = this.stack[this.stack.length - 1];
    if (s && s.update) s.update(dt);
  },

  draw: function () {
    var ctx = this.ctx;
    for (var i = 0; i < this.stack.length; i++) {
      var s = this.stack[i];
      ctx.fillStyle = i === 0 ? 'rgba(8,10,14,0.62)' : 'rgba(8,10,14,0.3)';
      ctx.fillRect(0, 0, 1280, 720);
      if (s.draw) s.draw(ctx);
    }
    // held stack at cursor
    if (this.heldStack) {
      drawItemSlotContent(ctx, this.heldStack, this.mx - 20, this.my - 20, 40);
    }
    // tooltip
    if (this.tooltip && this.tooltipT > 0) {
      var w = textW(this.tooltip, 2) + 16;
      var tx = Math.min(this.mx + 14, 1280 - w - 6), ty = this.my - 26;
      uiPanel(ctx, tx, ty, w, 24);
      drawText(ctx, this.tooltip, tx + 8, ty + 6, { s: 2, col: '#ffffff' });
    }
    // cursor
    drawCursor(ctx, this.mx, this.my, this.clickAnim > 0);
  },

  setTooltip: function (t) {
    if (t) { this.tooltip = t; this.tooltipT = 0.4; }
  }
};

// ---------------- drawing helpers ----------------
function uiPanel(ctx, x, y, w, h) {
  ctx.fillStyle = 'rgba(24,27,34,0.92)';
  ctx.fillRect(x, y, w, h);
  ctx.strokeStyle = '#5c6474';
  ctx.lineWidth = 2;
  ctx.strokeRect(x + 1, y + 1, w - 2, h - 2);
  ctx.strokeStyle = 'rgba(255,255,255,0.08)';
  ctx.strokeRect(x + 3, y + 3, w - 6, h - 6);
}

function uiButton(ctx, x, y, w, h, label, opt) {
  opt = opt || {};
  var hov = opt.hover, dis = opt.disabled;
  ctx.fillStyle = dis ? 'rgba(28,30,36,0.9)' : (hov ? '#3d5a34' : 'rgba(48,54,66,0.95)');
  ctx.fillRect(x, y, w, h);
  ctx.strokeStyle = dis ? '#3a3f4a' : (hov ? '#7dc242' : '#6a7386');
  ctx.lineWidth = 2;
  ctx.strokeRect(x + 1, y + 1, w - 2, h - 2);
  drawText(ctx, label, x + w / 2, y + h / 2 - 7, {
    s: 2, col: dis ? '#6a7078' : '#ffffff', align: 'center'
  });
  if (opt.sub) drawText(ctx, opt.sub, x + w / 2, y + h - 15, { s: 1.5, col: '#9aa2ae', align: 'center' });
  return hov && !dis;
}

function uiTab(ctx, x, y, w, h, label, iconId, selected) {
  ctx.fillStyle = selected ? 'rgba(62,84,54,0.97)' : 'rgba(34,38,46,0.95)';
  ctx.fillRect(x, y, w, h);
  ctx.strokeStyle = selected ? '#7dc242' : '#565e6e';
  ctx.lineWidth = 2;
  ctx.strokeRect(x + 1, y + 1, w - 2, h - 2);
  if (iconId !== undefined) {
    var ic = itemIcon(iconId);
    if (ic) ctx.drawImage(ic, x + w / 2 - 12, y + 4, 24, 24);
    drawText(ctx, label, x + w / 2, y + h - 16, { s: 1.4, col: selected ? '#d8f0c0' : '#aeb6c2', align: 'center' });
  } else {
    drawText(ctx, label, x + w / 2, y + h / 2 - 7, { s: 2, col: selected ? '#d8f0c0' : '#c8ceda', align: 'center' });
  }
}

function drawCursor(ctx, x, y, pressed) {
  ctx.save();
  ctx.translate(x, y);
  if (pressed) ctx.scale(0.85, 0.85);
  ctx.fillStyle = '#ffffff';
  ctx.strokeStyle = '#1a1a1a';
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.moveTo(0, 0); ctx.lineTo(0, 18); ctx.lineTo(5, 13); ctx.lineTo(9, 21); ctx.lineTo(13, 19); ctx.lineTo(9, 11); ctx.lineTo(16, 10);
  ctx.closePath();
  ctx.fill(); ctx.stroke();
  ctx.restore();
}

// ---------------- item icons ----------------
var _iconCache = {};
function itemIcon(id) {
  if (_iconCache[id]) return _iconCache[id];
  var c;
  if (id < 256) {
    var def = BD[id];
    if (def.cross || def.special) {
      c = Tex.spriteIcon(def.tex.all || 'stone', 48);
    } else {
      var top = def.tex.all || def.tex.top || def.tex.side;
      var side = def.tex.all || def.tex.side || def.tex.top;
      if (def.slab) c = Tex.cubeIcon(top, side, 48);
      else c = Tex.cubeIcon(top, side, 48);
    }
  } else {
    var idef2 = idef(id);
    c = Tex.spriteIcon(idef2.sprite || 'stone', 48);
  }
  _iconCache[id] = c;
  return c;
}

function drawItemSlotContent(ctx, item, x, y, size) {
  if (!item) return;
  var ic = itemIcon(item.id);
  if (ic) ctx.drawImage(ic, x, y, size, size);
  if (item.n > 1) {
    drawText(ctx, item.n, x + size - 4, y + size - 16, { s: 1.6, col: '#ffffff', align: 'right' });
  }
  // durability
  var def = idef(item.id);
  if (item.dur !== undefined && def.dur && item.dur < def.dur) {
    var f = item.dur / def.dur;
    ctx.fillStyle = '#111';
    ctx.fillRect(x + 4, y + size - 6, size - 8, 4);
    ctx.fillStyle = f > 0.5 ? '#7dc242' : f > 0.25 ? '#e8c83a' : '#d84a3a';
    ctx.fillRect(x + 4, y + size - 6, (size - 8) * f, 4);
  }
}

function uiSlot(ctx, x, y, size, item, opt) {
  opt = opt || {};
  ctx.fillStyle = opt.highlight ? 'rgba(90,110,80,0.95)' : 'rgba(16,18,24,0.85)';
  ctx.fillRect(x, y, size, size);
  ctx.strokeStyle = opt.hover ? '#e8eef4' : '#4a5262';
  ctx.lineWidth = 2;
  ctx.strokeRect(x + 1, y + 1, size - 2, size - 2);
  if (opt.ghost) {
    ctx.globalAlpha = 0.35;
    drawItemSlotContent(ctx, opt.ghost, x + 6, y + 6, size - 12);
    ctx.globalAlpha = 1;
  }
  drawItemSlotContent(ctx, item, x + 4, y + 4, size - 8);
}

// ---------------- slot interaction ----------------
// slot: {x,y,size, get, set, region, accepts}
function slotAt(screen, mx, my) {
  for (var i = 0; i < screen.slots.length; i++) {
    var s = screen.slots[i];
    if (mx >= s.x && mx < s.x + s.size && my >= s.y && my < s.y + s.size) return s;
  }
  return null;
}

function handleSlotClick(screen, slot, btn) {
  var player = GAME.player;
  if (!slot) { 
    if (UI.heldStack && btn === 0) { // drop into void? throw item
      var d = player.dir();
      Entities.spawnItem(UI.heldStack, player.x + d[0], player.eyeY() - 0.2, player.z + d[2], d[0] * 5, 3, d[2] * 5);
      UI.heldStack = null;
      return;
    }
    return;
  }
  var cur = slot.get();
  var held = UI.heldStack;
  if (btn === 0) {
    // left: place all / pick up / swap / merge
    if (!held) {
      if (cur) { slot.set(null); UI.heldStack = cur; SND.play('click', { vol: 0.4 }); }
    } else {
      if (slot.accepts && !slot.accepts(held)) return;
      if (!cur) { slot.set(held); UI.heldStack = null; }
      else if (cur.id === held.id && cur.dur === undefined) {
        var max = idef(cur.id).stack || 64;
        var move = Math.min(held.n, max - cur.n);
        cur.n += move; held.n -= move;
        slot.set(cur);
        if (held.n <= 0) UI.heldStack = null;
      } else {
        if (slot.accepts && !slot.accepts(cur)) { /* can't swap out */ }
        else { slot.set(held); UI.heldStack = cur; }
      }
      SND.play('click', { vol: 0.4 });
    }
  } else if (btn === 2) {
    // right: split half / place one
    if (!held) {
      if (cur && cur.n > 1) {
        var half = Math.ceil(cur.n / 2);
        UI.heldStack = { id: cur.id, n: half, dur: cur.dur };
        cur.n -= half;
        slot.set(cur.n > 0 ? cur : null);
        SND.play('click', { vol: 0.4 });
      } else if (cur) {
        UI.heldStack = cur; slot.set(null);
        SND.play('click', { vol: 0.4 });
      }
    } else {
      if (slot.accepts && !slot.accepts(held)) return;
      if (!cur) {
        slot.set({ id: held.id, n: 1, dur: held.dur });
        held.n--;
        if (held.n <= 0) UI.heldStack = null;
      } else if (cur.id === held.id && cur.n < (idef(cur.id).stack || 64)) {
        cur.n++; held.n--;
        slot.set(cur);
        if (held.n <= 0) UI.heldStack = null;
      }
      SND.play('click', { vol: 0.4 });
    }
  }
  if (screen.onChange) screen.onChange();
}

function quickMove(screen, slot) {
  // shift-click: move between regions
  var item = slot.get();
  if (!item) return;
  var from = slot.region, player = GAME.player;
  function placeInto(arr, accept) {
    // merge then empty
    for (var i = 0; i < arr.length; i++) {
      if (arr[i].get && arr[i].get() && arr[i].get().id === item.id && item.dur === undefined) {
        var cur = arr[i].get();
        var max = idef(cur.id).stack || 64;
        var move = Math.min(item.n, max - cur.n);
        cur.n += move; item.n -= move;
        arr[i].set(cur);
        if (item.n <= 0) { slot.set(null); return true; }
      }
    }
    for (var j = 0; j < arr.length; j++) {
      if (arr[j].get && !arr[j].get()) {
        if (arr[j].accepts && !arr[j].accepts(item)) continue;
        arr[j].set(item);
        slot.set(null);
        return true;
      }
    }
    return false;
  }
  if (from === 'chest' || from === 'furnace-out') {
    placeInto(screen.invSlots.concat(screen.hotSlots));
  } else if (from === 'inv' || from === 'hotbar') {
    if (screen.chestSlots) placeInto(screen.chestSlots);
    else if (slot.acceptsArmor && item.id >= 256 && idef(item.id).aslot !== undefined) {
      player.armor[idef(item.id).aslot] = item; slot.set(null);
    }
    else if (from === 'inv') placeInto(screen.hotSlots);
    else placeInto(screen.invSlots);
  } else if (from === 'armor') {
    placeInto(screen.invSlots.concat(screen.hotSlots));
  }
  if (screen.onChange) screen.onChange();
  SND.play('click', { vol: 0.4 });
}

// ============================================================
// shared screen layout: inventory grid + hotbar
// ============================================================
function baseInvScreen() {
  return {
    slots: [],
    invSlots: [], hotSlots: [],
    buildPlayerGrid: function (x0, y0) {
      var player = GAME.player, sz = 44;
      this.invSlots = []; this.hotSlots = [];
      // main grid 3x9
      for (var r = 0; r < 3; r++) for (var c = 0; c < 9; c++) {
        (function (scr, idx, r, c) {
          var s = {
            x: x0 + c * (sz + 4), y: y0 + r * (sz + 4), size: sz, region: 'inv',
            get: function () { return player.inv[9 + idx]; },
            set: function (v) { player.inv[9 + idx] = v; }
          };
          scr.invSlots.push(s); scr.slots.push(s);
        })(this, r * 9 + c, r, c);
      }
      // hotbar
      for (var h = 0; h < 9; h++) {
        (function (scr, idx) {
          var s = {
            x: x0 + idx * (sz + 4), y: y0 + 3 * (sz + 4) + 10, size: sz, region: 'hotbar',
            get: function () { return player.inv[idx]; },
            set: function (v) { player.inv[idx] = v; }
          };
          scr.hotSlots.push(s); scr.slots.push(s);
        })(this, h);
      }
    },
    drawPlayerGrid: function (ctx) {
      for (var i = 0; i < this.slots.length; i++) {
        var s = this.slots[i];
        uiSlot(ctx, s.x, s.y, s.size, s.get(), {
          hover: UI.mx >= s.x && UI.mx < s.x + s.size && UI.my >= s.y && UI.my < s.y + s.size
        });
      }
      // hotbar selection marker
      var hb0 = this.hotSlots[0];
      drawText(ctx, 'Hotbar', hb0.x, hb0.y - 14, { s: 1.5, col: '#9aa2ae' });
    },
    onWheel: function (d) { },
    handleCommon: function (mx, my, btn, ev) {
      var slot = slotAt(this, mx, my);
      if (slot) {
        if (ev && ev.shiftKey) quickMove(this, slot);
        else handleSlotClick(this, slot, btn);
        UI.clickAnim = 0.12;
        return true;
      }
      return false;
    },
    drawHeldName: function (ctx) {
      var t = UI.stack[UI.stack.length - 1];
      var slot = slotAt(this, UI.mx, UI.my);
      if (slot && slot.get()) {
        var def = idef(slot.get().id);
        var label = def.name;
        if (slot.get().n > 1) label += ' x' + slot.get().n;
        drawText(ctx, label, 640, 690, { s: 2, col: '#ffffff', align: 'center' });
        UI.setTooltip(def.name);
      } else if (UI.heldStack) {
        drawText(ctx, idef(UI.heldStack.id).name, 640, 690, { s: 2, col: '#ffffff', align: 'center' });
      }
    }
  };
}

// ============================================================
// inventory screen (armor + grid + crafting entry)
// ============================================================
function InventoryScreen() {
  var scr = baseInvScreen();
  scr.blocksGame = false;
  scr.draw = function (ctx) {
    uiPanel(ctx, 320, 40, 640, 640);
    drawText(ctx, GAME.player.world.mode === 'creative' ? 'Creative Inventory' : 'Inventory', 640, 62, { s: 3, align: 'center' });
    this.slots = [];
    // armor slots (left column)
    var player = GAME.player;
    var armorLabels = ['Helmet', 'Chestplate', 'Leggings', 'Boots'];
    this.armorSlots = [];
    for (var a = 0; a < 4; a++) {
      (function (scr2, idx) {
        var s = {
          x: 356, y: 130 + idx * 52, size: 44, region: 'armor',
          accepts: function (item) { return item.id >= 256 && idef(item.id).aslot === idx; },
          get: function () { return GAME.player.armor[idx]; },
          set: function (v) { GAME.player.armor[idx] = v; if (v) { v.dur = v.dur !== undefined ? v.dur : idef(v.id).dur; } }
        };
        scr2.armorSlots.push(s); scr2.slots.push(s);
      })(this, a);
    }
    // player preview (flat composite from entity atlas)
    drawPlayerFlat(ctx, 480, 130, GAME.skinIdx || 0);
    // crafting button
    var cb = uiButton(ctx, 480, 330, 180, 40, 'Crafting  [E]', { hover: UI.mx > 480 && UI.mx < 660 && UI.my > 330 && UI.my < 370 });
    if (cb && UI.clickAnim === 0) { }
    this.craftBtn = { x: 480, y: 330, w: 180, h: 40 };
    // creative palette button (creative mode)
    if (player.world.mode === 'creative') {
      this.palBtn = { x: 480, y: 380, w: 180, h: 40 };
      uiButton(ctx, 480, 380, 180, 40, 'Item Palette', { hover: this.hoverPal });
    } else this.palBtn = null;
    // grids
    this.buildPlayerGrid(360, 440);
    this.drawPlayerGrid(ctx);
    // draw armor + labels
    for (var a2 = 0; a2 < 4; a2++) {
      var s2 = this.armorSlots[a2];
      uiSlot(ctx, s2.x, s2.y, s2.size, s2.get(), {
        hover: UI.mx >= s2.x && UI.mx < s2.x + s2.size && UI.my >= s2.y && UI.my < s2.y + s2.size,
        ghost: ghostArmor(a2)
      });
    }
    this.drawHeldName(ctx);
    this.hoverCraft = UI.mx > this.craftBtn.x && UI.mx < this.craftBtn.x + this.craftBtn.w && UI.my > this.craftBtn.y && UI.my < this.craftBtn.y + this.craftBtn.h;
    if (this.palBtn) this.hoverPal = UI.mx > this.palBtn.x && UI.mx < this.palBtn.x + this.palBtn.w && UI.my > this.palBtn.y && UI.my < this.palBtn.y + this.palBtn.h;
  };
  scr.onClick = function (mx, my, btn, ev) {
    if (this.handleCommon(mx, my, btn, ev)) return;
    if (this.hoverCraft) { UI.pop(); UI.push(new CraftingScreen(false)); return; }
    if (this.palBtn && this.hoverPal) { UI.push(new CreativeScreen()); return; }
  };
  scr.onKey = function (k) {
    if (k === 'e' || k === 'E') { UI.pop(); return true; }
  };
  return scr;
}

function ghostArmor(idx) {
  // faint silhouette of armor type
  var keys = ['helmet', 'chestplate', 'leggings', 'boots'];
  for (var m = 0; m < 4; m++) {
    var id = iid(keys[idx] + '_' + ['leather', 'iron', 'gold', 'diamond'][m]);
    if (id >= 0) return { id: id, n: 1 };
  }
  return null;
}

function drawPlayerFlat(ctx, x, y, skinIdx) {
  // composite flat front view from entity tiles
  var p = 'pl' + (skinIdx || 0);
  function tile(name, dx, dy, dw, dh) {
    var xy = ENT.idx[p + '_' + name];
    if (!xy) return;
    ctx.drawImage(ENT.canvas, xy[0], xy[1], 16, 16, x + dx, y + dy, dw, dh);
  }
  tile('hf', 26, 0, 40, 40);       // head front
  tile('bf', 26, 40, 40, 60);      // body front
  tile('ar', 8, 40, 20, 60);       // left arm
  tile('ar', 64, 40, 20, 60);      // right arm
  tile('lg', 26, 100, 19, 60);     // left leg
  tile('lg', 47, 100, 19, 60);     // right leg
  // armor overlay
  var player = GAME ? GAME.player : null;
  if (player) {
    var armorNames = ['helmet', 'chestplate', 'leggings', 'boots'];
    for (var a = 0; a < 4; a++) {
      var it = player.armor[a];
      if (!it) continue;
      var key = idef(it.id).key;
      var mat = key.split('_')[1];
      var col = { leather: '#8a5a3a', iron: '#c9c9c1', gold: '#f7e95c', diamond: '#63e7e0' }[mat] || '#c9c9c1';
      ctx.globalAlpha = 0.45;
      ctx.fillStyle = col;
      if (a === 0) ctx.fillRect(x + 26, y + 0, 40, 24);
      if (a === 1) ctx.fillRect(x + 26, y + 40, 40, 60);
      if (a === 2) ctx.fillRect(x + 26, y + 100, 40, 56);
      if (a === 3) ctx.fillRect(x + 24, y + 152, 44, 12);
      ctx.globalAlpha = 1;
    }
  }
}

// ============================================================
// crafting screen — the LCE tabbed recipe book
// ============================================================
function CraftingScreen(atTable) {
  var scr = {};
  scr.blocksGame = false;
  scr.atTable = atTable;
  scr.cat = 'structures';
  scr.sel = 0;
  scr.scroll = 0;
  scr.slots = [];
  scr.recipes = [];
  scr.filter = '';

  scr.rebuild = function () {
    var rs = [];
    for (var i = 0; i < RECIPES.length; i++) {
      var r = RECIPES[i];
      if (!atTable && r.table) continue;
      if (iid(r.out) < 0) continue;
      rs.push(r);
    }
    this.recipes = rs;
    if (this.sel >= rs.length) this.sel = Math.max(0, rs.length - 1);
  };
  scr.rebuild();

  scr.visibleRecipes = function () {
    var out = [];
    for (var i = 0; i < this.recipes.length; i++) {
      if (this.recipes[i].cat === this.cat) out.push(this.recipes[i]);
    }
    return out;
  };

  var CATS = CRAFT_CATS;

  scr.draw = function (ctx) {
    uiPanel(ctx, 90, 30, 1100, 660);
    drawText(ctx, atTable ? 'Crafting' : 'Crafting (2\u00D72)', 640, 48, { s: 3, align: 'center' });
    // tabs
    var tw = 118, tx = 106;
    for (var i = 0; i < CATS.length; i++) {
      uiTab(ctx, tx + i * (tw + 4), 74, tw, 52, CATS[i].label, iid(CATS[i].icon), this.cat === CATS[i].key);
    }
    var vis = this.visibleRecipes();
    // recipe list (left)
    var lx = 110, ly = 140, rw = 380, rh = 46;
    uiPanel(ctx, lx - 6, ly - 6, rw + 12, 460);
    var maxShow = 9;
    if (this.scroll > Math.max(0, vis.length - maxShow)) this.scroll = Math.max(0, vis.length - maxShow);
    for (var v = 0; v < maxShow; v++) {
      var idx = v + this.scroll;
      if (idx >= vis.length) break;
      var rec = vis[idx];
      var can = GAME.player.canCraft(rec);
      var sel = idx === this.sel;
      var ry = ly + v * (rh + 4);
      ctx.fillStyle = sel ? 'rgba(62,84,54,0.95)' : 'rgba(22,25,32,0.9)';
      ctx.fillRect(lx, ry, rw, rh);
      ctx.strokeStyle = sel ? '#7dc242' : '#3e4552';
      ctx.lineWidth = 2;
      ctx.strokeRect(lx + 1, ry + 1, rw - 2, rh - 2);
      ctx.globalAlpha = can ? 1 : 0.45;
      var ic = itemIcon(iid(rec.out));
      if (ic) ctx.drawImage(ic, lx + 6, ry + 3, 40, 40);
      drawText(ctx, idef(iid(rec.out)).name + (rec.outN > 1 ? ' \u00D7' + rec.outN : ''), lx + 56, ry + 9, { s: 1.8, col: can ? '#ffffff' : '#8a92a0' });
      if (!can) drawText(ctx, 'Missing items', lx + rw - 8, ry + 16, { s: 1.4, col: '#d8746a', align: 'right' });
      ctx.globalAlpha = 1;
    }
    // scrollbar
    if (vis.length > maxShow) {
      var sbh = 460 * maxShow / vis.length;
      var sby = ly - 6 + (460 - sbh) * this.scroll / (vis.length - maxShow);
      ctx.fillStyle = '#4a5262';
      ctx.fillRect(lx + rw + 2, sby, 6, sbh);
    }
    // detail (right)
    var dx = 520, dy = 140;
    uiPanel(ctx, dx, dy - 6, 640, 300);
    if (vis.length && vis[this.sel]) {
      var rec2 = vis[this.sel];
      var big = itemIcon(iid(rec2.out));
      if (big) ctx.drawImage(big, dx + 24, dy + 16, 84, 84);
      drawText(ctx, idef(iid(rec2.out)).name, dx + 130, dy + 26, { s: 2.6, col: '#ffffff' });
      if (rec2.outN > 1) drawText(ctx, '\u00D7' + rec2.outN, dx + 130, dy + 56, { s: 2, col: '#c8d0c0' });
      drawText(ctx, atTable ? 'Crafting Table' : 'Pocket Crafting', dx + 130, dy + 84, { s: 1.5, col: '#8a92a0' });
      // ingredients
      drawText(ctx, 'Requires:', dx + 24, dy + 116, { s: 1.8, col: '#c8d0da' });
      var ix = dx + 24;
      for (var g = 0; g < rec2.ing.length; g++) {
        var ing = rec2.ing[g];
        var ingId = iid(ing[0]);
        var have = GAME.player.countItem(ing[0]);
        var gy = dy + 138;
        var ic2 = itemIcon(ingId);
        if (ic2) ctx.drawImage(ic2, ix, gy, 44, 44);
        uiPanel(ctx, ix - 1, gy - 1, 46, 46);
        var ok = have >= ing[1];
        drawText(ctx, have + '/' + ing[1], ix + 22, gy + 46, { s: 1.6, col: ok ? '#7dc242' : '#d8746a', align: 'center' });
        ix += 66;
      }
      // craft buttons
      var can2 = GAME.player.canCraft(rec2);
      var b1x = dx + 24, b1y = dy + 226;
      this.btnCraft = { x: b1x, y: b1y, w: 220, h: 46 };
      uiButton(ctx, b1x, b1y, 220, 46, 'Craft', { disabled: !can2, hover: can2 && this.hoverCraft });
      this.btnMax = { x: b1x + 236, y: b1y, w: 220, h: 46 };
      var maxN = can2 ? this.maxCraftable(rec2) : 0;
      uiButton(ctx, b1x + 236, b1y, 220, 46, 'Craft All (' + maxN + ')', { disabled: maxN < 1, hover: maxN > 0 && this.hoverMax });
      this.hoverCraft = UI.mx > b1x && UI.mx < b1x + 220 && UI.my > b1y && UI.my < b1y + 46;
      this.hoverMax = UI.mx > b1x + 236 && UI.mx < b1x + 456 && UI.my > b1y && UI.my < b1y + 46;
      this.curRecipe = rec2;
    } else {
      drawText(ctx, 'No recipes in this category', dx + 100, dy + 120, { s: 2, col: '#8a92a0' });
      this.curRecipe = null;
    }
    // inventory grid below
    var base = baseInvScreen();
    this.slots = [];
    this.invSlots = []; this.hotSlots = [];
    base.buildPlayerGrid.call(this, 360, 460);
    for (var s2 = 0; s2 < this.slots.length; s2++) {
      var sl = this.slots[s2];
      uiSlot(ctx, sl.x, sl.y, sl.size, sl.get(), {
        hover: UI.mx >= sl.x && UI.mx < sl.x + sl.size && UI.my >= sl.y && UI.my < sl.y + sl.size
      });
    }
    drawText(ctx, atTable ? 'Press E or ESC to close' : 'Press E to close', 640, 692, { s: 1.6, col: '#8a92a0', align: 'center' });
  };

  scr.maxCraftable = function (rec) {
    var n = Infinity;
    for (var i = 0; i < rec.ing.length; i++) {
      n = Math.min(n, Math.floor(GAME.player.countItem(rec.ing[i][0]) / rec.ing[i][1]));
    }
    return Math.min(n === Infinity ? 0 : n, 64);
  };

  scr.craft = function (times) {
    var rec = this.curRecipe;
    if (!rec || !GAME.player.canCraft(rec)) return;
    if (times === -1) times = this.maxCraftable(rec);
    if (times < 1) return;
    times = Math.min(times, 64);
    for (var t = 0; t < times; t++) {
      if (!GAME.player.canCraft(rec)) break;
      GAME.player.consumeItems(rec.ing);
      var outId = iid(rec.out);
      var def = idef(outId);
      var item = { id: outId, n: rec.outN };
      if (def.dur) item.dur = def.dur;
      if (!GAME.player.pickup(item)) Entities.spawnItem(item, GAME.player.x, GAME.player.y + 1, GAME.player.z);
    }
    SND.play('pop');
    GAME.player.world.stats.crafted += times;
    if (GAME.onCrafted) GAME.onCrafted(rec, times);
  };

  scr.onClick = function (mx, my, btn) {
    // tabs
    var tw = 118, tx = 106;
    for (var i = 0; i < CRAFT_CATS.length; i++) {
      if (mx > tx + i * (tw + 4) && mx < tx + i * (tw + 4) + tw && my > 74 && my < 126) {
        this.cat = CRAFT_CATS[i].key; this.sel = 0; this.scroll = 0;
        SND.play('click', { vol: 0.5 });
        return;
      }
    }
    // recipe rows
    var vis = this.visibleRecipes();
    var lx = 110, ly = 140, rh = 46;
    for (var v = 0; v < 9; v++) {
      var idx = v + this.scroll;
      if (idx >= vis.length) break;
      var ry = ly + v * (rh + 4);
      if (mx > lx && mx < lx + 380 && my > ry && my < ry + rh) {
        this.sel = idx;
        SND.play('click', { vol: 0.5 });
        if (GAME.player.canCraft(vis[idx]) && UI.clickAnim === 0) { } // single click selects
        return;
      }
    }
    // craft buttons
    if (this.hoverCraft && this.curRecipe) { this.craft(1); return; }
    if (this.hoverMax && this.curRecipe) { this.craft(-1); return; }
    // slots
    this.handleCommon = baseInvScreen().handleCommon;
    this.handleCommon(mx, my, btn);
  };

  scr.onWheel = function (d) {
    var vis = this.visibleRecipes();
    if (UI.mx < 500) {
      this.scroll += d > 0 ? 1 : -1;
      if (this.scroll < 0) this.scroll = 0;
      if (this.scroll > Math.max(0, vis.length - 9)) this.scroll = Math.max(0, vis.length - 9);
    }
  };

  scr.onKey = function (k) {
    var vis = this.visibleRecipes();
    if (k === 'ArrowDown') { this.sel = Math.min(vis.length - 1, this.sel + 1); this.scrollToSel(); return true; }
    if (k === 'ArrowUp') { this.sel = Math.max(0, this.sel - 1); this.scrollToSel(); return true; }
    if (k === 'Enter') { this.craft(1); return true; }
    if (k === 'm' || k === 'M') { this.craft(-1); return true; }
    if (k === 'e' || k === 'E') { UI.pop(); return true; }
    if (k === 'Tab') {
      var ci = 0;
      for (var i = 0; i < CRAFT_CATS.length; i++) if (CRAFT_CATS[i].key === this.cat) ci = i;
      this.cat = CRAFT_CATS[(ci + 1) % CRAFT_CATS.length].key;
      this.sel = 0; this.scroll = 0;
      return true;
    }
  };
  scr.scrollToSel = function () {
    if (this.sel < this.scroll) this.scroll = this.sel;
    if (this.sel > this.scroll + 8) this.scroll = this.sel - 8;
  };
  return scr;
}

// ============================================================
// chest screen
// ============================================================
function ChestScreen(x, y, z) {
  var scr = baseInvScreen();
  scr.blocksGame = false;
  var key = x + ',' + y + ',' + z;
  var be = GAME.world.be[key];
  if (!be || be.type !== 'chest') { be = { type: 'chest', items: [] }; GAME.world.be[key] = be; }
  while (be.items.length < 27) be.items.push(null);
  scr.draw = function (ctx) {
    uiPanel(ctx, 320, 40, 640, 640);
    drawText(ctx, 'Chest', 640, 62, { s: 3, align: 'center' });
    this.slots = [];
    this.chestSlots = [];
    // chest grid 3x9
    for (var r = 0; r < 3; r++) for (var c = 0; c < 9; c++) {
      (function (scr2, idx) {
        var s = {
          x: 360 + c * 48, y: 110 + r * 48, size: 44, region: 'chest',
          get: function () { return be.items[idx]; },
          set: function (v) { be.items[idx] = v; }
        };
        scr2.chestSlots.push(s); scr2.slots.push(s);
      })(this, r * 9 + c);
    }
    this.buildPlayerGrid(360, 300);
    for (var i = 0; i < this.slots.length; i++) {
      var s = this.slots[i];
      uiSlot(ctx, s.x, s.y, s.size, s.get(), {
        hover: UI.mx >= s.x && UI.mx < s.x + s.size && UI.my >= s.y && UI.my < s.y + s.size
      });
    }
    this.drawHeldName(ctx);
  };
  scr.onClick = function (mx, my, btn, ev) { this.handleCommon(mx, my, btn, ev); };
  scr.onKey = function (k) { if (k === 'e' || k === 'E') { UI.pop(); return true; } };
  scr.onClose = function () {
    // auto-take battle chest contents tracking
    if (GAME.onChestClosed) GAME.onChestClosed(be);
  };
  return scr;
}

// ============================================================
// furnace screen
// ============================================================
function FurnaceScreen(x, y, z) {
  var scr = baseInvScreen();
  scr.blocksGame = false;
  var key = x + ',' + y + ',' + z;
  var be = GAME.world.be[key];
  if (!be || be.type !== 'furnace') { be = { type: 'furnace', in: null, fuel: null, out: null, cook: 0, fuelLeft: 0, fuelMax: 1 }; GAME.world.be[key] = be; }
  scr.draw = function (ctx) {
    uiPanel(ctx, 320, 40, 640, 640);
    drawText(ctx, 'Furnace', 640, 62, { s: 3, align: 'center' });
    this.slots = [];
    var self = this;
    var inSlot = {
      x: 420, y: 130, size: 52, region: 'furnace-in',
      get: function () { return be.in; },
      set: function (v) { be.in = v; }
    };
    var fuelSlot = {
      x: 420, y: 220, size: 52, region: 'furnace-fuel',
      get: function () { return be.fuel; },
      set: function (v) { be.fuel = v; },
      accepts: function (item) { return !!FUEL[idef(item.id).key]; }
    };
    var outSlot = {
      x: 620, y: 175, size: 52, region: 'furnace-out',
      get: function () { return be.out; },
      set: function (v) { be.out = v; }
    };
    this.slots.push(inSlot, fuelSlot, outSlot);
    // flame + arrow
    var lit = be.fuelLeft > 0;
    ctx.fillStyle = lit ? '#e87e1e' : '#4a4a52';
    var fh = lit ? 10 + Math.sin(GAME.time * 6) * 3 : 10;
    ctx.fillRect(480, 236 - fh, 20, fh);
    // arrow progress
    ctx.fillStyle = '#3a4050';
    ctx.fillRect(490, 156, 100, 14);
    ctx.fillStyle = '#d8d8d8';
    ctx.fillRect(490, 156, 100 * (be.cook / 10), 14);
    this.buildPlayerGrid(360, 300);
    for (var i = 0; i < this.slots.length; i++) {
      var s = this.slots[i];
      uiSlot(ctx, s.x, s.y, s.size, s.get(), {
        hover: UI.mx >= s.x && UI.mx < s.x + s.size && UI.my >= s.y && UI.my < s.y + s.size
      });
    }
    drawText(ctx, 'Input', 420, 114, { s: 1.5, col: '#8a92a0', align: 'center' });
    drawText(ctx, 'Fuel', 420, 204, { s: 1.5, col: '#8a92a0', align: 'center' });
    this.drawHeldName(ctx);
  };
  scr.onClick = function (mx, my, btn, ev) { this.handleCommon(mx, my, btn, ev); };
  scr.onKey = function (k) { if (k === 'e' || k === 'E') { UI.pop(); return true; } };
  return scr;
}

// ============================================================
// creative palette
// ============================================================
function CreativeScreen() {
  var scr = {};
  scr.blocksGame = false;
  scr.cat = 'blocks';
  scr.scroll = 0;
  scr.slots = [];
  var cats = [
    { key: 'blocks', label: 'Blocks' },
    { key: 'deco', label: 'Deco' },
    { key: 'food', label: 'Food' },
    { key: 'materials', label: 'Materials' },
    { key: 'tools', label: 'Tools' },
    { key: 'combat', label: 'Combat' }
  ];
  scr.itemsFor = function () {
    var out = [];
    if (this.cat === 'blocks') {
      for (var i = 1; i < BD.length; i++) {
        var d = BD[i];
        if (d.key === 'AIR' || d.key === 'FIRE' || d.key === 'DOOR_U' || d.key === 'BED_HEAD' || d.key === 'FURNACE_LIT' || d.key === 'WHEAT') continue;
        if (d.hard < 0 && d.key !== 'WATER' && d.key !== 'LAVA') continue;
        out.push(i);
      }
    } else {
      for (var j = 0; j < ID.length; j++) {
        var it = ID[j];
        var k = it.key;
        var c = this.cat;
        if (c === 'food' && (it.food || ['egg', 'sugar', 'wheat', 'seeds', 'bonemeal'].indexOf(k) >= 0)) out.push(it.id);
        else if (c === 'materials' && ['stick', 'coal', 'charcoal', 'iron_ingot', 'gold_ingot', 'diamond', 'flint', 'string', 'feather', 'leather', 'brick_mat', 'clay_ball', 'bone', 'gunpowder', 'redstone_dust', 'rotten_flesh', 'paper', 'book', 'slimeball', 'dye_red', 'dye_yellow', 'dye_green'].indexOf(k) >= 0) out.push(it.id);
        else if (c === 'tools' && (it.tool || ['bow', 'arrow', 'fishing_rod', 'flintsteel', 'shears', 'bucket', 'water_bucket', 'lava_bucket', 'milk_bucket', 'door_item', 'bed_item', 'sign_item'].indexOf(k) >= 0)) out.push(it.id);
        else if (c === 'combat' && (it.armor || k === 'golden_apple')) out.push(it.id);
      }
    }
    return out;
  };
  scr.draw = function (ctx) {
    uiPanel(ctx, 200, 30, 880, 660);
    drawText(ctx, 'Creative Palette', 640, 48, { s: 3, align: 'center' });
    var tx = 216;
    for (var i = 0; i < cats.length; i++) {
      uiTab(ctx, tx + i * 140, 74, 136, 40, cats[i].label, undefined, this.cat === cats[i].key);
    }
    var items = this.itemsFor();
    var cols = 11, cell = 62;
    var maxRows = 6;
    var maxItems = cols * maxRows;
    var pages = Math.ceil(items.length / maxItems);
    if (this.scroll < 0) this.scroll = 0;
    if (this.scroll > Math.max(0, items.length - maxItems)) this.scroll = Math.max(0, items.length - maxItems);
    uiPanel(ctx, 216, 130, 848, maxRows * cell + 20);
    for (var v = 0; v < maxItems; v++) {
      var idx = v + this.scroll;
      if (idx >= items.length) break;
      var x = 228 + (v % cols) * cell, y = 142 + ((v / cols) | 0) * cell;
      var id = items[idx];
      var hov = UI.mx > x && UI.mx < x + 52 && UI.my > y && UI.my < y + 52;
      uiSlot(ctx, x, y, 52, { id: id, n: 1 }, { hover: hov });
      if (hov) UI.setTooltip(idef(id).name);
    }
    drawText(ctx, items.length + ' items \u2014 click to take a stack \u2014 right-click for one', 640, 660, { s: 1.6, col: '#8a92a0', align: 'center' });
  };
  scr.onClick = function (mx, my, btn) {
    var tx = 216;
    for (var i = 0; i < cats.length; i++) {
      if (mx > tx + i * 140 && mx < tx + i * 140 + 136 && my > 74 && my < 114) {
        this.cat = cats[i].key; this.scroll = 0;
        SND.play('click', { vol: 0.5 });
        return;
      }
    }
    var items = this.itemsFor();
    var cols = 11, cell = 62;
    for (var v = 0; v < cols * 6; v++) {
      var idx = v + this.scroll;
      if (idx >= items.length) break;
      var x = 228 + (v % cols) * cell, y = 142 + ((v / cols) | 0) * cell;
      if (mx > x && mx < x + 52 && my > y && my < y + 52) {
        var def = idef(items[idx]);
        var n = btn === 2 ? 1 : (def.stack || 64);
        var item = { id: items[idx], n: n };
        if (def.dur) item.dur = def.dur;
        if (!UI.heldStack) UI.heldStack = item;
        else if (UI.heldStack.id === items[idx]) UI.heldStack.n = Math.min(def.stack || 64, UI.heldStack.n + n);
        else UI.heldStack = item;
        SND.play('click', { vol: 0.5 });
        return;
      }
    }
  };
  scr.onWheel = function (d) {
    this.scroll += d > 0 ? 11 : -11;
    if (this.scroll < 0) this.scroll = 0;
    var items = this.itemsFor();
    if (this.scroll > Math.max(0, items.length - 66)) this.scroll = Math.max(0, items.length - 66);
  };
  scr.onKey = function (k) { if (k === 'e' || k === 'E') { UI.pop(); return true; } };
  return scr;
}

// ============================================================
// sign editor
// ============================================================
function SignScreen(x, y, z) {
  var scr = {};
  scr.blocksGame = false;
  var be = GAME.world.be[x + ',' + y + ',' + z];
  if (!be || be.type !== 'sign') { be = { type: 'sign', text: ['', '', '', ''] }; GAME.world.be[x + ',' + y + ',' + z] = be; }
  while (be.text.length < 4) be.text.push('');
  scr.line = 0;
  scr.draw = function (ctx) {
    uiPanel(ctx, 340, 160, 600, 400);
    drawText(ctx, 'Edit Sign', 640, 182, { s: 3, align: 'center' });
    for (var i = 0; i < 4; i++) {
      var ly = 230 + i * 60;
      var active = i === this.line;
      ctx.fillStyle = active ? 'rgba(62,84,54,0.95)' : 'rgba(16,18,24,0.85)';
      ctx.fillRect(380, ly, 520, 48);
      ctx.strokeStyle = active ? '#7dc242' : '#4a5262';
      ctx.lineWidth = 2;
      ctx.strokeRect(381, ly + 1, 518, 46);
      drawText(ctx, be.text[i] + (active && (GAME.time * 2 | 0) % 2 === 0 ? '_' : ''), 396, ly + 12, { s: 2, col: '#ffffff' });
    }
    drawText(ctx, 'Click a line, type your message, then Done', 640, 500, { s: 1.6, col: '#8a92a0', align: 'center' });
    var b = uiButton(ctx, 540, 520, 200, 44, 'Done', { hover: this.hoverDone });
    this.hoverDone = UI.mx > 540 && UI.mx < 740 && UI.my > 520 && UI.my < 564;
  };
  scr.onClick = function (mx, my) {
    if (this.hoverDone) { UI.pop(); return; }
    for (var i = 0; i < 4; i++) {
      var ly = 230 + i * 60;
      if (my > ly && my < ly + 48) { this.line = i; SND.play('click', { vol: 0.4 }); return; }
    }
  };
  scr.onKey = function (k, ev) {
    if (this.hoverDone && k === 'Enter') { UI.pop(); return true; }
    if (!ev) return false;
    var line = be.text[this.line];
    if (k === 'Backspace') { be.text[this.line] = line.slice(0, -1); return true; }
    if (k === 'Enter' || k === 'Tab') { this.line = (this.line + 1) % 4; return true; }
    if (ev.key && ev.key.length === 1 && line.length < 18) {
      be.text[this.line] = line + ev.key;
      SND.play('click', { vol: 0.15 });
      return true;
    }
    return false;
  };
  return scr;
}

window.UI = UI;
window.itemIcon = itemIcon;
window.InventoryScreen = InventoryScreen;
window.CraftingScreen = CraftingScreen;
window.ChestScreen = ChestScreen;
window.FurnaceScreen = FurnaceScreen;
window.CreativeScreen = CreativeScreen;
window.SignScreen = SignScreen;
window.uiPanel = uiPanel;
window.uiButton = uiButton;
window.uiTab = uiTab;
window.uiSlot = uiSlot;
window.drawPlayerFlat = drawPlayerFlat;

</script>
<script>
// ============================================================
// hud.js — in-game HUD: hotbar, health/hunger/armor/XP/air,
// crosshair, contextual button hints, toasts, overlays
// ============================================================
'use strict';

var HUD = {
  toasts: [],       // {title, sub, t, icon}
  message: null,    // {text, t}
  itemNameT: 0,
  fps: 0, fpsAcc: 0, fpsN: 0,
  hitmarkerT: 0,

  toast: function (title, sub, icon) {
    this.toasts.push({ title: title, sub: sub, icon: icon, t: 5 });
    if (this.toasts.length > 3) this.toasts.shift();
  },
  msg: function (text) {
    this.message = { text: text, t: 2.6 };
  },
  update: function (dt) {
    for (var i = this.toasts.length - 1; i >= 0; i--) {
      this.toasts[i].t -= dt;
      if (this.toasts[i].t <= 0) this.toasts.splice(i, 1);
    }
    if (this.message) {
      this.message.t -= dt;
      if (this.message.t <= 0) this.message = null;
    }
    this.itemNameT = Math.max(0, this.itemNameT - dt);
    this.hitmarkerT = Math.max(0, this.hitmarkerT - dt);
    this.fpsAcc += dt; this.fpsN++;
    if (this.fpsAcc >= 0.5) { this.fps = Math.round(this.fpsN / this.fpsAcc); this.fpsAcc = 0; this.fpsN = 0; }
  }
};

function drawHeart(ctx, x, y, fill, half) {
  ctx.save();
  ctx.translate(x, y);
  var c = fill === 2 ? '#c42222' : (fill === 1 ? '#c42222' : '#3a3a3a');
  ctx.fillStyle = '#1a0808';
  ctx.fillRect(0, 2, 3, 3); ctx.fillRect(6, 2, 3, 3);
  ctx.fillRect(0, 3, 9, 4); ctx.fillRect(2, 7, 5, 2); ctx.fillRect(3, 9, 3, 1);
  if (fill > 0) {
    ctx.fillStyle = c;
    ctx.fillRect(1, 3, 2, 2); ctx.fillRect(6, 3, 2, 2);
    ctx.fillRect(1, 4, 7, 3); ctx.fillRect(2, 7, 5, 2); ctx.fillRect(3, 9, 3, 1);
    if (fill === 1) { // half
      ctx.fillStyle = '#3a3a3a';
      ctx.fillRect(5, 3, 3, 2); ctx.fillRect(5, 4, 3, 3);
      ctx.fillStyle = '#c42222';
      ctx.fillRect(1, 3, 2, 2);
    }
    ctx.fillStyle = '#e85454';
    ctx.fillRect(1, 3, 2, 1);
  } else {
    ctx.fillStyle = '#3a3a3a';
    ctx.fillRect(1, 3, 7, 3); ctx.fillRect(2, 6, 5, 2);
  }
  ctx.restore();
}

function drawDrumstick(ctx, x, y, fill) {
  ctx.save();
  ctx.translate(x, y);
  if (fill > 0) {
    ctx.fillStyle = '#b06a2c';
    ctx.fillRect(2, 0, 5, 5);
    ctx.fillStyle = '#8a4a1c';
    ctx.fillRect(3, 1, 3, 3);
    ctx.fillStyle = '#e8d8c0';
    ctx.fillRect(1, 5, 3, 3);
    ctx.fillRect(0, 7, 2, 2);
  } else {
    ctx.fillStyle = '#3a3a3a';
    ctx.fillRect(2, 0, 5, 5);
    ctx.fillRect(1, 5, 3, 3);
  }
  ctx.restore();
}

function drawBubble(ctx, x, y) {
  ctx.fillStyle = '#dcecf8';
  ctx.fillRect(2, 0, 4, 2);
  ctx.fillRect(1, 1, 7, 4);
  ctx.fillRect(2, 5, 5, 2);
  ctx.fillStyle = '#8ab8e0';
  ctx.fillRect(2, 1, 2, 1);
}

HUD.draw = function (ctx, state) {
  var player = state.player, world = state.world;
  if (!player || !world) return;
  var creative = player.creative();
  var W = 1280;

  // ---- underwater / lava tint ----
  var eyeBlock = world.get(Math.floor(player.x), Math.floor(player.eyeY()), Math.floor(player.z));
  if (eyeBlock === B.WATER) {
    ctx.fillStyle = 'rgba(30,60,140,0.28)';
    ctx.fillRect(0, 0, 1280, 720);
  } else if (eyeBlock === B.LAVA) {
    ctx.fillStyle = 'rgba(200,60,10,0.55)';
    ctx.fillRect(0, 0, 1280, 720);
  }

  // ---- damage flash / vignette ----
  if (player.hurtFlash > 0) {
    ctx.fillStyle = 'rgba(200,20,20,' + (player.hurtFlash * 0.4) + ')';
    ctx.fillRect(0, 0, 1280, 720);
  }
  if (!creative && player.hp <= 6 && !player.dead) {
    var vg = ctx.createRadialGradient(640, 360, 300, 640, 360, 680);
    vg.addColorStop(0, 'rgba(120,0,0,0)');
    vg.addColorStop(1, 'rgba(120,0,0,' + (0.35 + Math.sin(state.time * 4) * 0.1) + ')');
    ctx.fillStyle = vg;
    ctx.fillRect(0, 0, 1280, 720);
  }

  // ---- crosshair ----
  if (!player.dead && !state.cam3 && !GAME.battleSpectate) {
    ctx.globalCompositeOperation = 'difference';
    ctx.fillStyle = '#c8c8c8';
    ctx.fillRect(637, 354, 6, 12);
    ctx.fillRect(634, 357, 12, 6);
    ctx.globalCompositeOperation = 'source-over';
    if (this.hitmarkerT > 0) {
      ctx.strokeStyle = 'rgba(255,255,255,' + this.hitmarkerT * 3 + ')';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(630, 348); ctx.lineTo(640, 358);
      ctx.moveTo(650, 348); ctx.lineTo(640, 358);
      ctx.moveTo(630, 368); ctx.lineTo(640, 358);
      ctx.moveTo(650, 368); ctx.lineTo(640, 358);
      ctx.stroke();
    }
  }

  // ---- sign text when looking at one ----
  if (state.lookSign) {
    var lines = state.lookSign.text;
    var y0 = 320;
    for (var sl = 0; sl < lines.length; sl++) {
      if (lines[sl]) drawText(ctx, lines[sl], 640, y0 + sl * 24, { s: 2, col: '#f0e8d0', align: 'center' });
    }
  }

  // ---- hotbar ----
  var hbY = 646, hbX = 640 - 9 * 46 / 2;
  for (var i = 0; i < 9; i++) {
    var x = hbX + i * 46;
    ctx.fillStyle = 'rgba(12,14,18,0.75)';
    ctx.fillRect(x, hbY, 44, 44);
    ctx.strokeStyle = i === player.sel ? '#ffffff' : '#565e6e';
    ctx.lineWidth = i === player.sel ? 3 : 2;
    ctx.strokeRect(x + 1, hbY + 1, 42, 42);
    var item = player.inv[i];
    if (item) {
      var ic = itemIcon(item.id);
      if (ic) ctx.drawImage(ic, x + 5, hbY + 5, 34, 34);
      if (item.n > 1) drawText(ctx, item.n, x + 40, hbY + 28, { s: 1.6, align: 'right' });
      if (item.dur !== undefined && idef(item.id).dur && item.dur < idef(item.id).dur) {
        var f = item.dur / idef(item.id).dur;
        ctx.fillStyle = '#111';
        ctx.fillRect(x + 6, hbY + 38, 32, 3);
        ctx.fillStyle = f > 0.5 ? '#7dc242' : f > 0.25 ? '#e8c83a' : '#d84a3a';
        ctx.fillRect(x + 6, hbY + 38, 32 * f, 3);
      }
    }
    drawText(ctx, i + 1, x + 4, hbY + 2, { s: 1.2, col: 'rgba(255,255,255,0.45)' });
  }

  // selected item name
  var held = player.inv[player.sel];
  if (held && this.itemNameT > 0) {
    drawText(ctx, idef(held.id).name, 640, hbY - 28, {
      s: 2, col: '#ffffff', align: 'center', alpha: Math.min(1, this.itemNameT)
    });
  }

  // ---- status bars (above hotbar) ----
  if (!creative) {
    // hearts
    var hp = player.hp;
    for (var h = 0; h < 10; h++) {
      var fill = hp >= (h + 1) * 2 ? 2 : (hp >= h * 2 + 1 ? 1 : 0);
      drawHeart(ctx, hbX + h * 18, 618, fill);
    }
    // hunger
    for (var f2 = 0; f2 < 10; f2++) {
      var fd = player.food >= (f2 + 1) * 2 ? 1 : 0;
      drawDrumstick(ctx, hbX + 9 * 46 - 90 + f2 * 18, 618, fd);
    }
    // armor
    var ap = player.armorPoints();
    if (ap > 0) {
      for (var a = 0; a < 10; a++) {
        var on = ap >= (a + 1) * 2 ? 1 : (ap >= a * 2 + 1 ? 0.5 : 0);
        ctx.fillStyle = on > 0 ? '#c9c9c1' : '#3a3a3a';
        ctx.fillRect(hbX + a * 18, 600, 8, 8);
        if (on === 0.5) { ctx.fillStyle = '#3a3a3a'; ctx.fillRect(hbX + a * 18 + 4, 600, 4, 8); }
      }
    }
    // XP bar
    var xpY = 634;
    ctx.fillStyle = 'rgba(10,12,16,0.8)';
    ctx.fillRect(hbX, xpY, 9 * 46 - 2, 7);
    ctx.fillStyle = '#7ef23a';
    ctx.fillRect(hbX, xpY, (9 * 46 - 2) * player.xpProgress(), 7);
    if (player.level > 0) {
      drawText(ctx, player.level, 640, xpY - 10, { s: 2, col: '#7ef23a', align: 'center' });
    }
    // air bubbles
    if (player.air < 10) {
      for (var b2 = 0; b2 < player.air; b2++) {
        drawBubble(ctx, hbX + 9 * 46 - 90 + b2 * 18, 596);
      }
    }
    // bow charge
    if (player.bowCharge >= 0.05) {
      ctx.fillStyle = 'rgba(10,12,16,0.8)';
      ctx.fillRect(560, 660, 160, 8);
      ctx.fillStyle = '#e8d8a0';
      ctx.fillRect(560, 660, 160 * player.bowCharge, 8);
    }
  }

  // ---- button hint bar (LCE-style contextual prompts) ----
  this.drawHints(ctx, state);

  // ---- toasts ----
  for (var t = 0; t < this.toasts.length; t++) {
    var toast = this.toasts[t];
    var alpha = Math.min(1, toast.t, (5 - toast.t) * 2);
    ctx.globalAlpha = alpha;
    var ty = 16 + t * 74;
    uiPanel(ctx, 16, ty, 380, 66);
    if (toast.icon !== undefined) {
      var tic = itemIcon(typeof toast.icon === 'number' ? toast.icon : iid(toast.icon));
      if (tic) ctx.drawImage(tic, 28, ty + 11, 44, 44);
    }
    drawText(ctx, toast.title, toast.icon !== undefined ? 86 : 32, ty + 12, { s: 2, col: '#ffe86a' });
    if (toast.sub) drawText(ctx, toast.sub, toast.icon !== undefined ? 86 : 32, ty + 36, { s: 1.6, col: '#c8d0da' });
    ctx.globalAlpha = 1;
  }

  // ---- center message ----
  if (this.message) {
    var mAlpha = Math.min(1, this.message.t);
    ctx.globalAlpha = mAlpha;
    drawText(ctx, this.message.text, 640, 300, { s: 2.4, col: '#ffffff', align: 'center' });
    ctx.globalAlpha = 1;
  }

  // ---- fishing indicator ----
  if (player.fishing && player.fishing.state === 'bite') {
    drawText(ctx, '! ! !', 640, 280, { s: 4, col: '#ffe86a', align: 'center' });
  }

  // ---- death screen ----
  if (player.dead) {
    ctx.fillStyle = 'rgba(120,10,10,0.45)';
    ctx.fillRect(0, 0, 1280, 720);
    drawText(ctx, 'You died!', 640, 260, { s: 6, col: '#ffffff', align: 'center' });
    if (player.respawnT > 0) {
      drawText(ctx, 'Respawning in ' + Math.ceil(player.respawnT) + '...', 640, 340, { s: 2.4, col: '#e8c8c8', align: 'center' });
    } else {
      drawText(ctx, 'Press SPACE or click to respawn', 640, 340, { s: 2.4, col: '#e8c8c8', align: 'center' });
    }
    if (state.world.mode === 'battle') {
      drawText(ctx, 'Spectating the rest of the round', 640, 380, { s: 1.8, col: '#c8a8a8', align: 'center' });
    }
  }

  // ---- sleep overlay ----
  if (state.sleepFade > 0) {
    ctx.fillStyle = 'rgba(0,0,0,' + Math.min(1, state.sleepFade) + ')';
    ctx.fillRect(0, 0, 1280, 720);
    if (state.sleepFade > 0.6) drawText(ctx, 'Sleeping...', 640, 340, { s: 3, col: '#d8d8e8', align: 'center' });
  }

  // ---- FPS (toggle) ----
  if (state.showFps) {
    drawText(ctx, this.fps + ' fps  ' + R.drawStats.chunks + ' chunks  ' + (R.drawStats.tris / 1000 | 0) + 'k tris', 1264, 8, { s: 1.5, col: '#9ae85a', align: 'right' });
  }

  // ---- battle HUD ----
  if (window.BT && BT.active) BT.drawHUD(ctx, state);
};

HUD.drawHints = function (ctx, state) {
  var player = state.player;
  var hints = [];
  if (player.dead) {
    hints.push(['SPACE', 'Respawn']);
  } else {
    var target = state.target;
    var held = player.inv[player.sel];
    var heldDef = held ? idef(held.id) : null;
    if (heldDef && heldDef.food) hints.push(['Hold RMB', 'Eat']);
    if (heldDef && heldDef.key === 'bow') hints.push(['Hold RMB', 'Draw bow']);
    if (target) {
      var tdef = BD[target.id];
      if (tdef.container === 'chest') hints.push(['RMB', 'Open chest']);
      else if (tdef.container === 'furnace') hints.push(['RMB', 'Use furnace']);
      else if (target.id === B.CRAFTING) hints.push(['RMB', 'Craft']);
      else if (tdef.special === 'door') hints.push(['RMB', 'Open/close']);
      else if (tdef.special === 'bed') hints.push(['RMB', 'Sleep']);
      else hints.push(['RMB', 'Place / Use']);
    } else hints.push(['RMB', 'Place / Use']);
    hints.push(['LMB', 'Mine / Attack']);
    hints.push(['E', 'Inventory']);
  }
  // draw centered pill bar
  var totalW = 0;
  for (var i = 0; i < hints.length; i++) totalW += textW('[' + hints[i][0] + '] ', 1.6) + textW(hints[i][1], 1.6) + 26;
  var x = 640 - totalW / 2, y = 706;
  ctx.fillStyle = 'rgba(10,12,16,0.55)';
  ctx.fillRect(x - 8, y - 4, totalW + 12, 22);
  for (var j = 0; j < hints.length; j++) {
    x += drawText(ctx, '[' + hints[j][0] + '] ', x, y, { s: 1.6, col: '#9ae85a', shadow: false });
    x += drawText(ctx, hints[j][1], x, y, { s: 1.6, col: '#d8dee8', shadow: false });
    x += 26;
  }
};

window.HUD = HUD;

</script>
<script>
// ============================================================
// menus.js — boot, title (live panorama), play menu, world
// list, world creation, settings, help/credits, achievements,
// leaderboards, skin packs, pause menu
// ============================================================
'use strict';

var OPTS = LS.get('mcx.opts', {
  mus: 0.45, sfx: 0.8, rd: 7, bright: 0.35, tex: 'vanilla',
  sens: 1, invY: false, fps: false, hints: true, skin: 0
});
function saveOpts() { LS.set('mcx.opts', OPTS); }

var MENU = { world: null, ready: false, camYaw: 0, camX: 0, camY: 80, camZ: 0, splash: '' };

var SPLASHES = [
  'Punch trees, get wood!', 'Now with 100% more keyboard!', 'Also try going outside!',
  'Blocks all the way down!', 'Handcrafted pixels!', 'Finite worlds, infinite fun!',
  'Watch out for creepers!', 'Water is wet!', 'Diamonds are forever!',
  'As seen in dreams!', 'Symmetrical arenas!', 'Do not dig straight down!',
  'Free range voxels!', 'Console soul, browser body!', 'Auto-save enabled!',
  'Beware the night!', 'Made of math and coffee!', 'Press E already!'
];

// ============================================================
// boot: generate menu panorama world
// ============================================================
function BootScreen(onDone) {
  var scr = {};
  scr.t = 0;
  scr.phase = 'logo';
  scr.logoT = 0;
  scr.genProg = 0;
  scr.genLabel = '';
  var started = false;
  scr.update = function (dt) {
    this.t += dt;
    if (this.phase === 'logo' && this.t > 2.2) {
      this.phase = 'gen';
      if (!started) {
        started = true;
        MENU.world = new World({ seed: 1337, size: 160, name: '__menu' });
        WG.gen(MENU.world, { structures: true }, function (label, f) {
          scr.genLabel = label; scr.genProg = f;
        }, function () {
          MENU.ready = true;
          onDone();
        });
      }
    }
  };
  scr.draw = function (ctx) {
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, 1280, 720);
    if (this.phase === 'logo') {
      var a = Math.min(1, this.t / 0.6) * Math.min(1, (2.2 - this.t) / 0.5);
      ctx.globalAlpha = Math.max(0, a);
      drawText(ctx, 'A PERSONAL FAN PROJECT', 640, 330, { s: 3, col: '#c8c8c8', align: 'center' });
      drawText(ctx, 'made with love for a classic', 640, 380, { s: 1.8, col: '#6a6a6a', align: 'center' });
      ctx.globalAlpha = 1;
    } else {
      drawText(ctx, 'Building the world...', 640, 340, { s: 2.4, col: '#c8c8c8', align: 'center' });
      uiPanel(ctx, 440, 380, 400, 20);
      ctx.fillStyle = '#7dc242';
      ctx.fillRect(444, 384, 392 * this.genProg, 12);
      if (this.genLabel) drawText(ctx, this.genLabel, 640, 416, { s: 1.6, col: '#8a92a0', align: 'center' });
    }
  };
  return scr;
}

// ============================================================
// title
// ============================================================
function TitleScreen() {
  var scr = {};
  scr.splashScale = 1;
  MENU.splash = SPLASHES[(Math.random() * SPLASHES.length) | 0];
  var items = [
    ['Play Game', function () { UI.push(PlayMenu()); }],
    ['Mini Games', function () { UI.push(BattleMainMenu()); }],
    ['Leaderboards', function () { UI.push(LeaderboardScreen()); }],
    ['Achievements', function () { UI.push(AchievementsScreen()); }],
    ['Skin Packs', function () { UI.push(SkinsScreen()); }],
    ['Help & Options', function () { UI.push(HelpScreen()); }]
  ];
  scr.update = function (dt) {
    this.splashScale = 1 + Math.sin(performance.now() / 240) * 0.06;
    MENU.camYaw += dt * 0.045;
  };
  scr.draw = function (ctx) {
    // logo
    var lx = 640, ly = 128;
    drawTitleText(ctx, 'MINECRAFT', lx, ly, 11, '#d8d8d8', '#3a3a3a', 7);
    drawText(ctx, 'XBOX 360 EDITION', lx, ly + 96, { s: 3, col: '#a8a8a8', align: 'center' });
    // splash
    ctx.save();
    ctx.translate(lx + 300, ly + 70);
    ctx.rotate(-0.18);
    ctx.scale(this.splashScale, this.splashScale);
    drawText(ctx, MENU.splash, 0, 0, { s: 2, col: '#ffe83a', align: 'center' });
    ctx.restore();
    // menu buttons
    var bw = 380, bh = 44, bx = 640 - bw / 2, by = 280;
    for (var i = 0; i < items.length; i++) {
      var hov = UI.mx > bx && UI.mx < bx + bw && UI.my > by + i * (bh + 8) && UI.my < by + i * (bh + 8) + bh;
      scr['hov' + i] = hov;
      uiButton(ctx, bx, by + i * (bh + 8), bw, bh, items[i][0], { hover: hov });
    }
    drawText(ctx, 'v1.0', 1272, 700, { s: 1.5, col: '#7a7a7a', align: 'right' });
    drawText(ctx, '\u00A9 fan recreation \u2014 see Credits', 8, 700, { s: 1.5, col: '#7a7a7a' });
  };
  scr.onClick = function (mx, my) {
    var bw = 380, bh = 44, bx = 640 - bw / 2, by = 280;
    for (var i = 0; i < items.length; i++) {
      if (my > by + i * (bh + 8) && my < by + i * (bh + 8) + bh && mx > bx && mx < bx + bw) {
        items[i][1]();
        return;
      }
    }
  };
  return scr;
}

// ============================================================
// play menu: world list
// ============================================================
function PlayMenu() {
  var scr = {};
  scr.scroll = 0;
  function worlds() {
    var list = worldIndex();
    // ensure tutorial world present
    var hasTut = false;
    for (var i = 0; i < list.length; i++) if (list[i].tutorial) hasTut = true;
    if (!hasTut) {
      list.unshift({ name: 'Tutorial World', tutorial: true, mode: 'tutorial', seed: 20250926, created: Date.now(), played: 0, diff: 2 });
      saveWorldIndex(list);
    }
    return list;
  }
  scr.draw = function (ctx) {
    uiPanel(ctx, 240, 40, 800, 640);
    drawText(ctx, 'Play Game', 640, 62, { s: 3, align: 'center' });
    var list = worlds();
    var wy = 108;
    var maxShow = 7;
    scr.rows = [];
    for (var i = 0; i < Math.min(maxShow, list.length); i++) {
      var entry = list[i + scr.scroll];
      var y = wy + i * 64;
      var hov = UI.mx > 262 && UI.mx < 1018 && UI.my > y && UI.my < y + 56;
      var idx = i + scr.scroll;
      scr.rows.push({ entry: entry, y: y, hov: hov });
      ctx.fillStyle = hov ? 'rgba(62,84,54,0.95)' : 'rgba(22,25,32,0.9)';
      ctx.fillRect(262, y, 756, 56);
      ctx.strokeStyle = hov ? '#7dc242' : '#3e4552';
      ctx.lineWidth = 2;
      ctx.strokeRect(263, y + 1, 754, 54);
      var ic = itemIcon(iid(entry.tutorial ? 'CRAFTING' : (entry.mode === 'creative' ? 'GRASS' : 'IRON_ORE')));
      if (ic) ctx.drawImage(ic, 276, y + 10, 36, 36);
      drawText(ctx, entry.name, 326, y + 8, { s: 2.2, col: '#ffffff' });
      var sub = (entry.tutorial ? 'Tutorial' : entry.mode === 'creative' ? 'Creative' : 'Survival') +
        '  \u2022  ' + (entry.diff === 0 ? 'Peaceful' : entry.diff === 1 ? 'Easy' : entry.diff === 3 ? 'Hard' : 'Normal') +
        '  \u2022  ' + timeAgo(entry.played);
      drawText(ctx, sub, 326, y + 34, { s: 1.6, col: '#8a92a0' });
      // delete button (not for tutorial)
      if (!entry.tutorial) {
        var dx = 986;
        var dhov = UI.mx > dx && UI.mx < dx + 26 && UI.my > y + 14 && UI.my < y + 42;
        drawText(ctx, '\u00D7', dx + 6, y + 14, { s: 2.6, col: dhov ? '#e85454' : '#6a7078' });
        scr.rows[scr.rows.length - 1].delHov = dhov;
      }
    }
    // scrollbar
    if (list.length > maxShow) {
      var sbh = 440 * maxShow / list.length;
      var sby = wy + (452 - sbh) * scr.scroll / (list.length - maxShow);
      ctx.fillStyle = '#4a5262';
      ctx.fillRect(1022, sby, 6, sbh);
    }
    // buttons
    var by2 = 600;
    scr.hovCreate = UI.mx > 262 && UI.mx < 512 && UI.my > by2 && UI.my < by2 + 48;
    uiButton(ctx, 262, by2, 250, 48, 'Create New World', { hover: scr.hovCreate });
    scr.hovBack = UI.mx > 768 && UI.mx < 1018 && UI.my > by2 && UI.my < by2 + 48;
    uiButton(ctx, 768, by2, 250, 48, 'Back', { hover: scr.hovBack });
    drawText(ctx, list.length + (list.length === 1 ? ' world' : ' worlds'), 640, by2 + 14, { s: 1.6, col: '#8a92a0', align: 'center' });
  };
  scr.onClick = function (mx, my) {
    if (this.hovCreate) { UI.push(CreateWorldScreen()); return; }
    if (this.hovBack) { UI.pop(); return; }
    for (var i = 0; i < (this.rows || []).length; i++) {
      var r = this.rows[i];
      if (my > r.y && my < r.y + 56 && mx > 262 && mx < 1018) {
        if (r.delHov) {
          deleteWorld(r.entry.name);
          SND.play('back');
          return;
        }
        startWorld(r.entry);
        return;
      }
    }
  };
  scr.onWheel = function (d) {
    var list = worlds();
    scr.scroll += d > 0 ? 1 : -1;
    scr.scroll = Math.max(0, Math.min(Math.max(0, list.length - 7), scr.scroll));
  };
  return scr;
}

function timeAgo(sec) {
  if (!sec) return 'never played';
  var s = Math.floor(sec);
  if (s < 60) return 'played moments ago';
  if (s < 3600) return 'played ' + Math.floor(s / 60) + ' min ago';
  return 'played ' + Math.floor(s / 3600) + ' h ago';
}

// ============================================================
// create world
// ============================================================
function CreateWorldScreen() {
  var scr = {};
  scr.name = '';
  scr.seed = '';
  scr.mode = 0; // 0 survival 1 creative
  scr.diff = 2;
  scr.focus = 'name';
  scr.draw = function (ctx) {
    uiPanel(ctx, 340, 90, 600, 560);
    drawText(ctx, 'Create World', 640, 114, { s: 3, align: 'center' });
    // name
    drawText(ctx, 'World Name', 380, 170, { s: 1.8, col: '#c8d0da' });
    this.drawInput(ctx, 380, 196, 520, this.name, this.focus === 'name', 'New World');
    // seed
    drawText(ctx, 'Seed (optional)', 380, 260, { s: 1.8, col: '#c8d0da' });
    this.drawInput(ctx, 380, 286, 520, this.seed, this.focus === 'seed', 'random');
    // mode
    drawText(ctx, 'Game Mode', 380, 350, { s: 1.8, col: '#c8d0da' });
    uiButton(ctx, 380, 376, 250, 44, 'Survival', { hover: this.mHovS });
    uiButton(ctx, 650, 376, 250, 44, 'Creative', { hover: this.mHovC });
    ctx.strokeStyle = this.mode === 0 ? '#7dc242' : '#3e4552';
    ctx.lineWidth = 3;
    ctx.strokeRect(381, 377, 248, 42);
    ctx.strokeStyle = this.mode === 1 ? '#7dc242' : '#3e4552';
    ctx.strokeRect(651, 377, 248, 42);
    // difficulty
    drawText(ctx, 'Difficulty', 380, 440, { s: 1.8, col: '#c8d0da' });
    var diffs = ['Peaceful', 'Easy', 'Normal', 'Hard'];
    for (var i = 0; i < 4; i++) {
      var dx = 380 + i * 133;
      uiButton(ctx, dx, 466, 127, 40, diffs[i], { hover: this['dHov' + i] });
      ctx.strokeStyle = this.diff === i ? '#7dc242' : '#3e4552';
      ctx.lineWidth = 3;
      ctx.strokeRect(dx + 1, 467, 125, 38);
    }
    // create/back
    this.hovCreate = UI.mx > 380 && UI.mx < 630 && UI.my > 540 && UI.my < 588;
    uiButton(ctx, 380, 540, 250, 48, 'Create World', { hover: this.hovCreate });
    this.hovBack = UI.mx > 650 && UI.mx < 900 && UI.my > 540 && UI.my < 588;
    uiButton(ctx, 650, 540, 250, 48, 'Back', { hover: this.hovBack });
    this.mHovS = UI.mx > 380 && UI.mx < 630 && UI.my > 376 && UI.my < 420;
    this.mHovC = UI.mx > 650 && UI.mx < 900 && UI.my > 376 && UI.my < 420;
    for (var d2 = 0; d2 < 4; d2++) this['dHov' + d2] = UI.mx > 380 + d2 * 133 && UI.mx < 380 + d2 * 133 + 127 && UI.my > 466 && UI.my < 506;
  };
  scr.drawInput = function (ctx, x, y, w, text, active, placeholder) {
    ctx.fillStyle = 'rgba(12,14,18,0.9)';
    ctx.fillRect(x, y, w, 42);
    ctx.strokeStyle = active ? '#7dc242' : '#4a5262';
    ctx.lineWidth = 2;
    ctx.strokeRect(x + 1, y + 1, w - 2, 40);
    var shown = text || placeholder;
    drawText(ctx, active ? shown + (((performance.now() / 400) | 0) % 2 ? '_' : '') : shown, x + 10, y + 10, {
      s: 2, col: text ? '#ffffff' : '#5a626e'
    });
  };
  scr.onClick = function (mx, my) {
    if (my > 196 && my < 238) this.focus = 'name';
    else if (my > 286 && my < 328) this.focus = 'seed';
    if (this.mHovS) { this.mode = 0; SND.play('click'); }
    if (this.mHovC) { this.mode = 1; SND.play('click'); }
    for (var i = 0; i < 4; i++) if (this['dHov' + i]) { this.diff = i; SND.play('click'); }
    if (this.hovBack) { UI.pop(); return; }
    if (this.hovCreate) {
      var name = this.name.trim() || 'New World';
      // unique name
      var list = worldIndex(), base = name, n = 2;
      while (list.some(function (w) { return w.name === name; })) name = base + ' ' + (n++);
      var seedStr = this.seed.trim();
      var seed;
      if (!seedStr) seed = (Math.random() * 0x7fffffff) | 0;
      else if (/^-?\d+$/.test(seedStr)) seed = parseInt(seedStr, 10) | 0;
      else seed = strSeed(seedStr);
      var entry = { name: name, seed: seed, mode: this.mode === 1 ? 'creative' : 'survival', diff: this.diff, created: Date.now(), played: 0 };
      list.push(entry);
      saveWorldIndex(list);
      startWorld(entry);
    }
  };
  scr.onKey = function (k, ev) {
    if (!ev) return false;
    var field = this.focus === 'name' ? 'name' : 'seed';
    if (k === 'Backspace') { this[field] = this[field].slice(0, -1); return true; }
    if (k === 'Tab') { this.focus = this.focus === 'name' ? 'seed' : 'name'; return true; }
    if (k === 'Enter' && this.focus === 'name') { this.focus = 'seed'; return true; }
    if (ev.key && ev.key.length === 1 && this[field].length < 20) {
      if (field === 'seed' || /[\w \-\.]/.test(ev.key)) {
        this[field] += ev.key;
        SND.play('click', { vol: 0.15 });
        return true;
      }
    }
    return false;
  };
  return scr;
}

// ============================================================
// settings
// ============================================================
function SettingsScreen(inGame) {
  var scr = {};
  scr.sliders = [
    { key: 'mus', label: 'Music Volume', min: 0, max: 1 },
    { key: 'sfx', label: 'Sound Volume', min: 0, max: 1 },
    { key: 'bright', label: 'Brightness', min: 0, max: 1 },
    { key: 'sens', label: 'Look Sensitivity', min: 0.3, max: 2.5 }
  ];
  scr.dragging = -1;
  scr.draw = function (ctx) {
    uiPanel(ctx, 320, 40, 640, 640);
    drawText(ctx, 'Options', 640, 62, { s: 3, align: 'center' });
    var y = 110;
    for (var i = 0; i < this.sliders.length; i++) {
      var s = this.sliders[i];
      drawText(ctx, s.label, 360, y, { s: 1.8, col: '#c8d0da' });
      var sx = 360, sw = 560, sy = y + 28;
      ctx.fillStyle = 'rgba(12,14,18,0.9)';
      ctx.fillRect(sx, sy, sw, 16);
      var f = (OPTS[s.key] - s.min) / (s.max - s.min);
      ctx.fillStyle = '#7dc242';
      ctx.fillRect(sx, sy, sw * f, 16);
      ctx.strokeStyle = '#4a5262';
      ctx.strokeRect(sx, sy, sw, 16);
      drawText(ctx, Math.round(OPTS[s.key] * 100) + '%', 940, sy - 2, { s: 1.6, col: '#8a92a0' });
      s._y = sy; s._x = sx; s._w = sw;
      y += 68;
    }
    // render distance stepper
    drawText(ctx, 'Render Distance', 360, y, { s: 1.8, col: '#c8d0da' });
    this.hovRdM = UI.mx > 360 && UI.mx < 396 && UI.my > y + 22 && UI.my < y + 54;
    this.hovRdP = UI.mx > 904 && UI.mx < 940 && UI.my > y + 22 && UI.my < y + 54;
    uiButton(ctx, 360, y + 22, 36, 32, '-', { hover: this.hovRdM });
    drawText(ctx, OPTS.rd + ' chunks', 650, y + 30, { s: 2, align: 'center' });
    uiButton(ctx, 904, y + 22, 36, 32, '+', { hover: this.hovRdP });
    y += 70;
    // texture pack
    drawText(ctx, 'Texture Pack', 360, y, { s: 1.8, col: '#c8d0da' });
    var packs = Object.keys(TEX_PACKS);
    for (var p = 0; p < packs.length; p++) {
      var px = 360 + p * 142;
      var phov = UI.mx > px && UI.mx < px + 134 && UI.my > y + 22 && UI.my < y + 54;
      this['pack' + p] = phov;
      uiButton(ctx, px, y + 22, 134, 32, packs[p].charAt(0).toUpperCase() + packs[p].slice(1), { hover: phov });
      ctx.strokeStyle = OPTS.tex === packs[p] ? '#7dc242' : '#3e4552';
      ctx.lineWidth = 3;
      ctx.strokeRect(px + 1, y + 23, 132, 30);
    }
    y += 76;
    // toggles
    var toggles = [
      ['fps', 'Show FPS'],
      ['invY', 'Invert Look Y'],
      ['hints', 'Button Hints']
    ];
    for (var t = 0; t < toggles.length; t++) {
      var tx = 360 + (t % 3) * 200, ty = y + Math.floor(t / 3) * 46;
      var thov = UI.mx > tx && UI.mx < tx + 188 && UI.my > ty && UI.my < ty + 38;
      this['tg' + t] = thov;
      uiButton(ctx, tx, ty, 188, 38, toggles[t][1] + (OPTS[toggles[t][0]] ? ': ON' : ': OFF'), { hover: thov });
    }
    this._tgY = y;
    y += 100;
    // credits note (allowed here + credits screen)
    drawText(ctx, 'This is a personal fan recreation \u2014 see Help & Credits', 640, 640, { s: 1.4, col: '#6a7078', align: 'center' });
    var bh = uiButton(ctx, 920, 560, 120, 44, 'Done', { hover: this.hovDone });
    this.hovDone = UI.mx > 920 && UI.mx < 1040 && UI.my > 560 && UI.my < 604;
    // drag handling
    if (this.dragging >= 0) {
      var s2 = this.sliders[this.dragging];
      var f2 = Math.max(0, Math.min(1, (UI.mx - s2._x) / s2._w));
      OPTS[s2.key] = s2.min + (s2.max - s2.min) * f2;
      applyOpts();
    }
  };
  scr.onClick = function (mx, my) {
    // sliders
    for (var i = 0; i < this.sliders.length; i++) {
      var s = this.sliders[i];
      if (my > s._y - 6 && my < s._y + 22) {
        this.dragging = i;
        var f = Math.max(0, Math.min(1, (mx - s._x) / s._w));
        OPTS[s.key] = s.min + (s.max - s.min) * f;
        applyOpts();
        return;
      }
    }
    this.dragging = -1;
    if (this.hovRdM && OPTS.rd > 3) { OPTS.rd--; applyOpts(); SND.play('click'); }
    if (this.hovRdP && OPTS.rd < 12) { OPTS.rd++; applyOpts(); SND.play('click'); }
    var packs = Object.keys(TEX_PACKS);
    for (var p = 0; p < packs.length; p++) {
      if (this['pack' + p]) {
        OPTS.tex = packs[p];
        applyOpts();
        SND.play('click');
      }
    }
    var toggles = ['fps', 'invY', 'hints'];
    for (var t = 0; t < 3; t++) {
      if (this['tg' + t]) { OPTS[toggles[t]] = !OPTS[toggles[t]]; applyOpts(); SND.play('click'); }
    }
    if (this.hovDone) { UI.pop(); saveOpts(); }
  };
  return scr;
}

function applyOpts() {
  SND.setVolumes(OPTS.sfx, OPTS.mus);
  R.renderDist = OPTS.rd;
  saveOpts();
}

// ============================================================
// help & options
// ============================================================
function HelpScreen() {
  var scr = {};
  scr.page = 0;
  var pages = ['Controls', 'Gameplay', 'Credits'];
  scr.draw = function (ctx) {
    uiPanel(ctx, 200, 30, 880, 660);
    drawText(ctx, 'Help & Options', 640, 52, { s: 3, align: 'center' });
    var tx = 216;
    for (var i = 0; i < pages.length; i++) {
      uiTab(ctx, tx + i * 180, 84, 176, 40, pages[i], undefined, this.page === i);
    }
    var y = 150;
    ctx.textBaseline = 'alphabetic';
    if (this.page === 0) {
      var rows = [
        ['W A S D', 'Move'],
        ['Mouse', 'Look around'],
        ['SPACE', 'Jump / swim up'],
        ['SHIFT', 'Sneak (and fly down)'],
        ['CTRL', 'Sprint'],
        ['Left Click', 'Mine block / attack'],
        ['Right Click', 'Place block / use item / interact'],
        ['1 - 9 / Wheel', 'Select hotbar slot'],
        ['E', 'Inventory & crafting'],
        ['Q', 'Drop item'],
        ['F', 'Toggle third-person view'],
        ['F3', 'Toggle debug stats'],
        ['ESC', 'Pause menu / close screen']
      ];
      for (var r = 0; r < rows.length; r++) {
        drawText(ctx, rows[r][0], 280, y + r * 32, { s: 1.8, col: '#9ae85a' });
        drawText(ctx, rows[r][1], 560, y + r * 32, { s: 1.8, col: '#d8dee8' });
      }
    } else if (this.page === 1) {
      var tips = [
        'Punch a tree to get your first wood.',
        'Open your inventory (E) and use the Crafting',
        'button \u2014 recipes are sorted into tabs.',
        'Craft a crafting table for the full recipe book.',
        'A pickaxe is needed to harvest stone and ores.',
        'Torches keep monsters from spawning nearby.',
        'Sleep in a bed to skip the night.',
        'Monsters burn in the morning sun. Use that!',
        'Dinner is served from a furnace: cook your food.',
        'Diamonds hide below height 15. Do not dig',
        'straight down!',
        'In Battle mini games: loot chests, gear up,',
        'and be the last one standing.'
      ];
      for (var t = 0; t < tips.length; t++) {
        drawText(ctx, tips[t], 260, y + t * 30, { s: 1.8, col: '#d8dee8' });
      }
    } else {
      var cr = [
        'This game is a personal, non-commercial fan',
        'recreation of the classic console edition of',
        'Minecraft, built from scratch for private use.',
        '',
        'It is not affiliated with, endorsed by, or',
        'connected to Mojang Studios or Microsoft.',
        '"Minecraft" is a trademark of Mojang Studios.',
        '',
        'Every texture, sound and piece of music in',
        'this build is generated procedurally by',
        'original code \u2014 no original game assets',
        'are included or distributed.',
        '',
        'Thanks to Mojang for the inspiration, and to',
        'the console-era players this is dedicated to.'
      ];
      for (var c = 0; c < cr.length; c++) {
        drawText(ctx, cr[c], 640, y - 10 + c * 30, { s: 1.8, col: '#d8dee8', align: 'center' });
      }
    }
    this.hovDone = UI.mx > 940 && UI.mx < 1060 && UI.my > 636 && UI.my < 676;
    uiButton(ctx, 940, 636, 120, 40, 'Done', { hover: this.hovDone });
  };
  scr.onClick = function (mx, my) {
    var tx = 216;
    for (var i = 0; i < 3; i++) {
      if (mx > tx + i * 180 && mx < tx + i * 180 + 176 && my > 84 && my < 124) { this.page = i; SND.play('click'); return; }
    }
    if (this.hovDone) UI.pop();
  };
  scr.onKey = function (k) {
    if (k === 'o' || k === 'O') { UI.push(SettingsScreen(GAME && !!GAME.world)); return true; }
  };
  return scr;
}

// ============================================================
// achievements screen
// ============================================================
function AchievementsScreen() {
  var scr = {};
  scr.scroll = 0;
  scr.draw = function (ctx) {
    uiPanel(ctx, 200, 30, 880, 660);
    var unlocked = 0, points = 0, totalP = 0;
    for (var a = 0; a < ACH_LIST.length; a++) {
      totalP += ACH_LIST[a].pts;
      if (achUnlocked(ACH_LIST[a].id)) { unlocked++; points += ACH_LIST[a].pts; }
    }
    drawText(ctx, 'Achievements', 640, 52, { s: 3, align: 'center' });
    drawText(ctx, 'G ' + points + ' / ' + totalP + '   \u2022   ' + unlocked + ' of ' + ACH_LIST.length, 640, 88, { s: 2, col: '#9ae85a', align: 'center' });
    var maxShow = 11;
    for (var i = 0; i < maxShow; i++) {
      var idx = i + this.scroll;
      if (idx >= ACH_LIST.length) break;
      var ach = ACH_LIST[idx];
      var y = 116 + i * 48;
      var got = achUnlocked(ach.id);
      ctx.fillStyle = got ? 'rgba(62,84,54,0.9)' : 'rgba(22,25,32,0.9)';
      ctx.fillRect(216, y, 848, 42);
      ctx.strokeStyle = got ? '#7dc242' : '#3e4552';
      ctx.strokeRect(217, y + 1, 846, 40);
      var ic = itemIcon(iid(got ? ach.icon : 'BEDROCK'));
      if (ic) { ctx.globalAlpha = got ? 1 : 0.5; ctx.drawImage(ic, 224, y + 3, 36, 36); ctx.globalAlpha = 1; }
      drawText(ctx, got ? ach.name : '???', 272, y + 6, { s: 2, col: got ? '#ffffff' : '#6a7078' });
      drawText(ctx, ach.desc, 272, y + 26, { s: 1.4, col: got ? '#a8b2a0' : '#565e68' });
      drawText(ctx, ach.pts + 'G', 1040, y + 12, { s: 2, col: got ? '#9ae85a' : '#565e68', align: 'right' });
    }
    // scrollbar
    if (ACH_LIST.length > maxShow) {
      var sbh = 528 * maxShow / ACH_LIST.length;
      var sby = 116 + (528 - sbh) * this.scroll / (ACH_LIST.length - maxShow);
      ctx.fillStyle = '#4a5262';
      ctx.fillRect(1064, sby, 6, sbh);
    }
  };
  scr.onWheel = function (d) {
    this.scroll += d > 0 ? 1 : -1;
    this.scroll = Math.max(0, Math.min(ACH_LIST.length - 11, this.scroll));
  };
  scr.onKey = function () { };
  return scr;
}

// ============================================================
// leaderboards
// ============================================================
function LeaderboardScreen() {
  var scr = {};
  scr.col = 'distance';
  var cols = [
    { key: 'distance', label: 'Distance' },
    { key: 'kills', label: 'Kills' },
    { key: 'crafted', label: 'Crafted' },
    { key: 'mined', label: 'Mined' },
    { key: 'playtime', label: 'Playtime' }
  ];
  scr.draw = function (ctx) {
    uiPanel(ctx, 200, 30, 880, 660);
    drawText(ctx, 'Leaderboards', 640, 52, { s: 3, align: 'center' });
    var tx = 216;
    for (var i = 0; i < cols.length; i++) {
      uiTab(ctx, tx + i * 172, 84, 168, 40, cols[i].label, undefined, this.col === cols[i].key);
    }
    var list = worldIndex().slice();
    for (var w = 0; w < list.length; w++) {
      var st = list[w].stats || {};
      list[w]._v = (st[this.col] || 0);
    }
    list.sort(function (a, b) { return b._v - a._v; });
    for (var r = 0; r < Math.min(9, list.length); r++) {
      var e = list[r];
      var y = 150 + r * 50;
      var medal = r === 0 ? '#f7e95c' : r === 1 ? '#c9c9c1' : r === 2 ? '#c88a4e' : '#565e68';
      drawText(ctx, (r + 1) + '.', 250, y, { s: 2.4, col: medal });
      var ic = itemIcon(iid(e.tutorial ? 'CRAFTING' : (e.mode === 'creative' ? 'GRASS' : 'IRON_ORE')));
      if (ic) ctx.drawImage(ic, 292, y - 18, 34, 34);
      drawText(ctx, e.name, 340, y - 8, { s: 2.2, col: '#ffffff' });
      drawText(ctx, e.tutorial ? 'Tutorial' : (e.mode === 'creative' ? 'Creative' : 'Survival'), 340, y + 14, { s: 1.4, col: '#8a92a0' });
      var val = e._v;
      var valStr;
      if (this.col === 'distance') valStr = Math.round(val) + ' m';
      else if (this.col === 'playtime') valStr = Math.floor(val / 60) + ' min';
      else valStr = '' + val;
      drawText(ctx, valStr, 1050, y, { s: 2.4, col: '#9ae85a', align: 'right' });
    }
    this.hovDone = UI.mx > 940 && UI.mx < 1060 && UI.my > 636 && UI.my < 676;
    uiButton(ctx, 940, 636, 120, 40, 'Done', { hover: this.hovDone });
  };
  scr.onClick = function (mx, my) {
    var tx = 216;
    for (var i = 0; i < 5; i++) {
      if (mx > tx + i * 172 && mx < tx + i * 172 + 168 && my > 84 && my < 124) { this.col = ['distance', 'kills', 'crafted', 'mined', 'playtime'][i]; SND.play('click'); return; }
    }
    if (this.hovDone) UI.pop();
  };
  return scr;
}

// ============================================================
// skin packs
// ============================================================
function SkinsScreen() {
  var scr = {};
  scr.draw = function (ctx) {
    uiPanel(ctx, 200, 30, 880, 660);
    drawText(ctx, 'Skin Packs', 640, 52, { s: 3, align: 'center' });
    drawText(ctx, 'All packs are free in this recreation', 640, 86, { s: 1.6, col: '#8a92a0', align: 'center' });
    for (var i = 0; i < PLAYER_SKINS.length; i++) {
      var col = i % 4, row = (i / 4) | 0;
      var x = 300 + col * 180, y = 130 + row * 230;
      var hov = UI.mx > x && UI.mx < x + 160 && UI.my > y && UI.my < y + 200;
      this['sk' + i] = hov;
      ctx.fillStyle = hov ? 'rgba(62,84,54,0.95)' : 'rgba(22,25,32,0.9)';
      ctx.fillRect(x, y, 160, 200);
      ctx.strokeStyle = OPTS.skin === i ? '#7dc242' : (hov ? '#a8d86a' : '#3e4552');
      ctx.lineWidth = OPTS.skin === i ? 3 : 2;
      ctx.strokeRect(x + 1, y + 1, 158, 198);
      drawPlayerFlat(ctx, x + 36, y + 22, i);
      ctx.save();
      ctx.translate(x + 80, y + 120);
      ctx.scale(1.15, 1.15);
      drawPlayerFlat(ctx, -40, -50, i);
      ctx.restore();
      drawText(ctx, PLAYER_SKINS[i].name, x + 80, y + 180, { s: 1.8, align: 'center', col: OPTS.skin === i ? '#d8f0c0' : '#ffffff' });
    }
  };
  scr.onClick = function () {
    for (var i = 0; i < PLAYER_SKINS.length; i++) {
      if (this['sk' + i]) {
        OPTS.skin = i;
        saveOpts();
        if (GAME && GAME.player) GAME.skinIdx = i;
        SND.play('click');
        return;
      }
    }
  };
  return scr;
}

// ============================================================
// pause menu
// ============================================================
function PauseScreen() {
  var scr = {};
  scr.draw = function (ctx) {
    var items = [
      ['Resume Game', 0],
      ['Options', 1],
      ['Help', 2],
      ['Save & Quit', 3]
    ];
    var bw = 380, bh = 46, bx = 640 - bw / 2, by = 250;
    drawText(ctx, 'Game Paused', 640, 180, { s: 3.4, align: 'center' });
    for (var i = 0; i < items.length; i++) {
      var hov = UI.mx > bx && UI.mx < bx + bw && UI.my > by + i * (bh + 10) && UI.my < by + i * (bh + 10) + bh;
      this['hov' + i] = hov;
      uiButton(ctx, bx, by + i * (bh + 10), bw, bh, items[i][0], { hover: hov });
    }
    var w = GAME && GAME.world;
    drawText(ctx, w ? w.name + '  \u2022  ' + (w.mode === 'creative' ? 'Creative' : w.mode === 'tutorial' ? 'Tutorial' : w.mode === 'battle' ? 'Battle' : 'Survival') : '', 640, 500, { s: 1.8, col: '#8a92a0', align: 'center' });
  };
  scr.onClick = function () {
    for (var i = 0; i < 4; i++) {
      if (!this['hov' + i]) continue;
      switch (i) {
        case 0: UI.pop(); break;
        case 1: UI.push(SettingsScreen(true)); break;
        case 2: UI.push(HelpScreen()); break;
        case 3: quitToTitle(); break;
      }
      return;
    }
  };
  scr.onKey = function (k) {
    if (k === 'Escape') { UI.pop(); return true; }
  };
  return scr;
}

window.OPTS = OPTS;
window.MENU = MENU;
window.applyOpts = applyOpts;
window.BootScreen = BootScreen;
window.TitleScreen = TitleScreen;
window.PlayMenu = PlayMenu;
window.CreateWorldScreen = CreateWorldScreen;
window.SettingsScreen = SettingsScreen;
window.HelpScreen = HelpScreen;
window.AchievementsScreen = AchievementsScreen;
window.LeaderboardScreen = LeaderboardScreen;
window.SkinsScreen = SkinsScreen;
window.PauseScreen = PauseScreen;

</script>
<script>
// ============================================================
// battle.js — Battle mini game: arena loot combat vs 7 bots,
// rounds, kill feed, scoreboard, spectator cam
// ============================================================
'use strict';

var BT = {
  active: false,
  world: null,
  bots: [],
  mapId: 0,
  round: 0,
  maxRounds: 3,
  roundState: 'idle', // idle | countdown | fight | over | matchend
  roundT: 0,
  killFeed: [],
  banner: null,
  chests: [],
  chestUsed: {},
  scores: {}, // name -> round wins
  kills: {},
  spectate: false,
  cam: { x: 0, y: 80, z: 0, yaw: 0, pitch: -0.3 }
};

var BOT_NAMES = ['Zed', 'Coco', 'Atlas', 'Pixel', 'Nova', 'Rex', 'Milo', 'Basil', 'Juno', 'Fig'];

// ---- main menu for mini games ----
function BattleMainMenu() {
  var scr = {};
  scr.map = 0;
  scr.draw = function (ctx) {
    uiPanel(ctx, 240, 60, 800, 600);
    drawText(ctx, 'Mini Games', 640, 84, { s: 3, align: 'center' });
    drawText(ctx, 'BATTLE', 640, 124, { s: 4, col: '#d8b44a', align: 'center' });
    drawText(ctx, 'Loot chests, gear up, and be the last one standing.', 640, 168, { s: 1.7, col: '#8a92a0', align: 'center' });
    // map cards
    for (var i = 0; i < BATTLE_MAPS.length; i++) {
      var x = 270 + i * 250, y = 200;
      var hov = UI.mx > x && UI.mx < x + 230 && UI.my > y && UI.my < y + 240;
      this['map' + i] = hov;
      ctx.fillStyle = hov ? 'rgba(62,84,54,0.95)' : 'rgba(22,25,32,0.9)';
      ctx.fillRect(x, y, 230, 240);
      ctx.strokeStyle = this.map === i ? '#7dc242' : (hov ? '#a8d86a' : '#3e4552');
      ctx.lineWidth = this.map === i ? 3 : 2;
      ctx.strokeRect(x + 1, y + 1, 228, 238);
      // mini preview: stylized
      drawMapPreview(ctx, x + 20, y + 16, i);
      drawText(ctx, BATTLE_MAPS[i].name, x + 115, y + 166, { s: 2.2, align: 'center' });
      drawText(ctx, BATTLE_MAPS[i].desc, x + 115, y + 192, { s: 1.3, align: 'center', col: '#8a92a0' });
      drawText(ctx, this.map === i ? 'SELECTED' : '', x + 115, y + 218, { s: 1.4, align: 'center', col: '#9ae85a' });
    }
    drawText(ctx, 'You + 7 bots  \u2022  best of 3 rounds', 640, 478, { s: 1.8, col: '#c8d0da', align: 'center' });
    this.hovStart = UI.mx > 350 && UI.mx < 600 && UI.my > 508 && UI.my < 556;
    uiButton(ctx, 350, 508, 250, 48, 'Start Battle', { hover: this.hovStart });
    this.hovBack = UI.mx > 680 && UI.mx < 930 && UI.my > 508 && UI.my < 556;
    uiButton(ctx, 680, 508, 250, 48, 'Back', { hover: this.hovBack });
  };
  scr.onClick = function () {
    for (var i = 0; i < 3; i++) if (this['map' + i]) { this.map = i; SND.play('click'); return; }
    if (this.hovBack) { UI.pop(); return; }
    if (this.hovStart) {
      UI.pop();
      startBattle(this.map);
    }
  };
  return scr;
}

function drawMapPreview(ctx, x, y, mapId) {
  ctx.save();
  ctx.beginPath();
  ctx.rect(x, y, 190, 130);
  ctx.clip();
  var grad = ctx.createLinearGradient(0, y, 0, y + 130);
  if (mapId === 0) { grad.addColorStop(0, '#7db4e8'); grad.addColorStop(1, '#6a9e3c'); }
  else if (mapId === 1) { grad.addColorStop(0, '#2a2a30'); grad.addColorStop(1, '#4a4a52'); }
  else { grad.addColorStop(0, '#8ec8f0'); grad.addColorStop(1, '#e2d8a0'); }
  ctx.fillStyle = grad;
  ctx.fillRect(x, y, 190, 130);
  if (mapId === 0) {
    ctx.fillStyle = '#8a8a92';
    ctx.fillRect(x + 70, y + 40, 50, 50);
    ctx.fillStyle = '#6a6a72';
    ctx.fillRect(x + 60, y + 80, 80, 10);
    for (var t = 0; t < 4; t++) ctx.fillRect(x + 10 + t * 45, y + 95, 22, 22);
  } else if (mapId === 1) {
    ctx.fillStyle = '#e87e1e';
    ctx.fillRect(x + 20, y + 100, 40, 12);
    ctx.fillRect(x + 130, y + 100, 40, 12);
    ctx.fillStyle = '#5a5a62';
    ctx.fillRect(x + 80, y + 30, 30, 80);
  } else {
    ctx.fillStyle = '#e2d8a0';
    ctx.beginPath(); ctx.arc(x + 95, y + 75, 38, 0, 7); ctx.fill();
    ctx.fillStyle = '#4a8a2e';
    ctx.beginPath(); ctx.arc(x + 95, y + 68, 20, 0, 7); ctx.fill();
    ctx.fillStyle = '#e2d8a0';
    ctx.beginPath(); ctx.arc(x + 30, y + 85, 18, 0, 7); ctx.fill();
    ctx.beginPath(); ctx.arc(x + 160, y + 85, 18, 0, 7); ctx.fill();
  }
  ctx.restore();
  ctx.strokeStyle = '#3e4552';
  ctx.strokeRect(x, y, 190, 130);
}

// ---- battle lifecycle ----
function startBattle(mapId) {
  UI.clear(); // drop menu screens before the gen screen
  showGenScreen('Preparing arena...', function (report, done) {
    var world = new World({ seed: (Math.random() * 0x7fffffff) | 0, size: 112, name: 'Battle', mode: 'battle', diff: 2 });
    WG.genBattle(world, mapId, function (l, f) { report('Preparing arena', f); }, function () {
      enterBattleWorld(world, mapId);
      done();
    });
  });
}

function enterBattleWorld(world, mapId) {
  BT.active = true;
  BT.world = world;
  BT.mapId = mapId;
  BT.bots = [];
  BT.scores = {};
  BT.kills = {};
  BT.round = 0;
  BT.roundState = 'idle';
  BT.killFeed = [];
  Entities.clear();
  // collect chests
  BT.chests = [];
  for (var k in world.be) {
    var be = world.be[k];
    if (be.type === 'chest') {
      var p = k.split(',');
      BT.chests.push({ x: +p[0], y: +p[1], z: +p[2], key: k });
    }
  }
  // switch main into battle mode
  startGameWorld(world, null);
  // bots
  var names = BOT_NAMES.slice();
  for (var i = 0; i < names.length; i++) { // shuffle
    var j = (Math.random() * names.length) | 0;
    var tmp = names[i]; names[i] = names[j]; names[j] = tmp;
  }
  for (var b = 0; b < 7; b++) {
    var skin = (Math.random() * PLAYER_SKINS.length) | 0;
    var bot = Entities.list.filter(function (e) { return e.type === 'bot'; });
    var e = {
      type: 'bot', model: 'player' + skin, skinIdx: skin, name: names[b],
      x: 0, y: 70, z: 0, vx: 0, vy: 0, vz: 0, yaw: 0, headYaw: 0, pitch: 0,
      w: 0.3, h: 1.8, hp: 20, maxHp: 20, hurtT: 0, dead: false, age: 0,
      moving: false, state: 'loot', stateT: 0, attackCd: 0,
      weapon: null, armorPts: 0, foodCount: 0, targetChest: null, target: null,
      fallDist: 0, eatT: 0, chatT: 0
    };
    e.tickFn = botTick;
    Entities.list.push(e);
    BT.bots.push(e);
    BT.scores[e.name] = 0;
    BT.kills[e.name] = 0;
  }
  BT.scores[GAMERTAG] = 0;
  BT.kills[GAMERTAG] = 0;
  startBattleRound();
}

function refillBattleChests() {
  var rng = mulberry32((Math.random() * 1e9) | 0);
  for (var i = 0; i < BT.chests.length; i++) {
    var c = BT.chests[i];
    var be = BT.world.be[c.key];
    if (!be) continue;
    var tier = be.lootTier;
    if (!tier) {
      // infer tier by distance to center
      var d = Math.sqrt((c.x - BT.world.size / 2) ** 2 + (c.z - BT.world.size / 2) ** 2);
      tier = d < 20 ? 'center' : d < 38 ? 'edge' : 'pod';
    }
    be.items = rollLoot(rng, tier);
    be.lootTier = tier;
  }
  BT.chestUsed = {};
}

function startBattleRound() {
  BT.round++;
  BT.roundState = 'countdown';
  BT.roundT = 4.2;
  refillBattleChests();
  var world = BT.world;
  var spawns = world.battle.spawns;
  var player = GAME.player;
  // player reset
  player.hp = 20; player.food = 20; player.dead = false;
  player.inv = []; for (var i = 0; i < 36; i++) player.inv.push(null);
  player.armor = [null, null, null, null];
  player.xp = 0; player.level = 0;
  var ps = spawns[0];
  player.x = ps[0]; player.y = ps[1]; player.z = ps[2];
  player.vx = player.vy = player.vz = 0;
  player.yaw = Math.atan2(world.size / 2 - player.x, world.size / 2 - player.z);
  // bots reset
  for (var b = 0; b < BT.bots.length; b++) {
    var e = BT.bots[b];
    var sp = spawns[(b + 1) % spawns.length];
    e.x = sp[0]; e.y = sp[1]; e.z = sp[2];
    e.vx = e.vy = e.vz = 0;
    e.hp = 20; e.dead = false;
    e.weapon = null; e.armorPts = 0; e.foodCount = 0;
    e.state = 'loot'; e.targetChest = null; e.target = null;
    e.yaw = Math.atan2(world.size / 2 - e.x, world.size / 2 - e.z);
  }
  Entities.list = Entities.list.filter(function (x) { return x.type === 'bot'; });
  BT.spectate = false;
  GAME.battleSpectate = false;
  BT.banner = { text: 'ROUND ' + BT.round, t: 2.4, big: true };
  SND.play('levelup', { vol: 0.5 });
}

function aliveCombatants() {
  var n = 0;
  if (!GAME.player.dead) n++;
  for (var i = 0; i < BT.bots.length; i++) if (!BT.bots[i].dead) n++;
  return n;
}

BT.tick = function (dt) {
  if (!BT.active) return;
  // kill feed decay
  for (var k = BT.killFeed.length - 1; k >= 0; k--) {
    BT.killFeed[k].t -= dt;
    if (BT.killFeed[k].t <= 0) BT.killFeed.splice(k, 1);
  }
  if (BT.banner) {
    BT.banner.t -= dt;
    if (BT.banner.t <= 0) BT.banner = null;
  }
  if (BT.roundState === 'countdown') {
    BT.roundT -= dt;
    if (BT.roundT <= 0) {
      BT.roundState = 'fight';
      BT.banner = { text: 'FIGHT!', t: 1.4, big: true };
      SND.play('achieve', { vol: 0.6 });
    }
    return;
  }
  if (BT.roundState === 'fight') {
    if (aliveCombatants() <= 1) {
      endBattleRound();
    }
    // timeout: 4 minutes → sudden death (everyone takes damage)
    BT.roundT += dt;
    if (BT.roundT > 240) {
      GAME.player.hurt(1, null, 'starve');
      for (var b = 0; b < BT.bots.length; b++) if (!BT.bots[b].dead) Entities.hurt(BT.bots[b], 2, null, 'sudden');
    }
    // spectate cam control
    if (BT.spectate) {
      var sp = BT.camSpeed || 14;
      var cy = Math.cos(BT.cam.yaw), sy = Math.sin(BT.cam.yaw);
      if (INPUT.keys['KeyW']) { BT.cam.x -= sy * sp * dt; BT.cam.z -= cy * sp * dt; }
      if (INPUT.keys['KeyS']) { BT.cam.x += sy * sp * dt; BT.cam.z += cy * sp * dt; }
      if (INPUT.keys['KeyA']) { BT.cam.x -= cy * sp * dt; BT.cam.z += sy * sp * dt; }
      if (INPUT.keys['KeyD']) { BT.cam.x += cy * sp * dt; BT.cam.z -= sy * sp * dt; }
      if (INPUT.keys['Space']) BT.cam.y += sp * dt;
      if (INPUT.keys['ShiftLeft']) BT.cam.y -= sp * dt;
      BT.cam.x = Math.max(2, Math.min(BT.world.size - 2, BT.cam.x));
      BT.cam.z = Math.max(2, Math.min(BT.world.size - 2, BT.cam.z));
      BT.cam.y = Math.max(66, Math.min(120, BT.cam.y));
    }
  }
  if (BT.roundState === 'over') {
    BT.roundT -= dt;
    if (BT.roundT <= 0) {
      if (BT.round >= BT.maxRounds || someoneWonMatch()) showBattleResults();
      else startBattleRound();
    }
  }
};

function someoneWonMatch() {
  var need = 2;
  for (var n in BT.scores) if (BT.scores[n] >= need) return true;
  return false;
}

function endBattleRound() {
  BT.roundState = 'over';
  BT.roundT = 5;
  var winner = null;
  if (!GAME.player.dead) { winner = GAMERTAG; GAME.player.hp = 20; }
  for (var i = 0; i < BT.bots.length; i++) if (!BT.bots[i].dead) { winner = BT.bots[i].name; BT.bots[i].hp = 20; }
  if (winner) {
    BT.scores[winner] = (BT.scores[winner] || 0) + 1;
    BT.banner = { text: winner + ' wins the round!', t: 4, big: true };
    if (winner === GAMERTAG) {
      unlockAch('last_standing');
    }
  } else {
    BT.banner = { text: 'Draw!', t: 4, big: true };
  }
  SND.play(winner === GAMERTAG ? 'achieve' : 'die', { vol: 0.5 });
}

function showBattleResults() {
  BT.roundState = 'matchend';
  var scr = {};
  scr.draw = function (ctx) {
    ctx.fillStyle = 'rgba(8,10,14,0.7)';
    ctx.fillRect(0, 0, 1280, 720);
    uiPanel(ctx, 320, 80, 640, 560);
    drawText(ctx, 'Match Over', 640, 110, { s: 3.4, align: 'center' });
    var standings = [];
    for (var n in BT.scores) standings.push({ name: n, wins: BT.scores[n], kills: BT.kills[n] || 0 });
    standings.sort(function (a, b) { return b.wins - a.wins || b.kills - a.kills; });
    for (var i = 0; i < standings.length; i++) {
      var y = 170 + i * 50;
      var me = standings[i].name === GAMERTAG;
      ctx.fillStyle = me ? 'rgba(62,84,54,0.9)' : 'rgba(22,25,32,0.9)';
      ctx.fillRect(356, y, 568, 42);
      drawText(ctx, (i + 1) + '.', 380, y + 10, { s: 2.2, col: i === 0 ? '#f7e95c' : '#c8d0da' });
      drawText(ctx, standings[i].name + (me ? ' (you)' : ''), 424, y + 10, { s: 2, col: me ? '#9ae85a' : '#ffffff' });
      drawText(ctx, standings[i].wins + ' wins', 800, y + 10, { s: 2, col: '#c8d0da' });
      drawText(ctx, standings[i].kills + ' kills', 906, y + 10, { s: 2, col: '#8a92a0' });
    }
    this.hovAgain = UI.mx > 380 && UI.mx < 620 && UI.my > 560 && UI.my < 606;
    uiButton(ctx, 380, 560, 240, 46, 'Play Again', { hover: this.hovAgain });
    this.hovQuit = UI.mx > 660 && UI.mx < 900 && UI.my > 560 && UI.my < 606;
    uiButton(ctx, 660, 560, 240, 46, 'Quit to Title', { hover: this.hovQuit });
  };
  scr.onClick = function () {
    if (this.hovAgain) {
      UI.pop();
      var mapId = BT.mapId;
      cleanupBattle();
      startBattle(mapId);
    }
    if (this.hovQuit) {
      UI.pop();
      cleanupBattle();
      quitToTitle();
    }
  };
  UI.push(scr);
}

function cleanupBattle() {
  BT.active = false;
  BT.bots = [];
  BT.roundState = 'idle';
}

// ---- battle hooks from entities/player ----
BT.onEntityKilled = function (e, from) {
  if (!BT.active) return;
  var victimName = e.type === 'bot' ? e.name : GAMERTAG;
  var killerName = null;
  if (from) {
    if (from === GAME.player) killerName = GAMERTAG;
    else if (from.type === 'bot') killerName = from.name;
  }
  if (killerName && killerName !== victimName) {
    BT.kills[killerName] = (BT.kills[killerName] || 0) + 1;
    BT.killFeed.unshift({ text: killerName + ' defeated ' + victimName, t: 5 });
  } else {
    BT.killFeed.unshift({ text: victimName + ' died', t: 5 });
  }
  if (BT.killFeed.length > 5) BT.killFeed.pop();
  // bot drops its gear as items
  if (e.type === 'bot' && e.weapon) {
    Entities.spawnItem(e.weapon, e.x, e.y + 0.5, e.z);
  }
  if (victimName === GAMERTAG) {
    BT.spectate = true;
    GAME.battleSpectate = true;
    BT.cam.x = GAME.player.x; BT.cam.y = GAME.player.y + 4; BT.cam.z = GAME.player.z;
    // lift the camera out of any solid blocks so spectating isn't inside a wall
    for (var lift = 0; lift < 40 && BT.world.get(Math.floor(BT.cam.x), Math.floor(BT.cam.y), Math.floor(BT.cam.z)) !== 0; lift++) BT.cam.y += 1;
    BT.cam.yaw = GAME.player.yaw; BT.cam.pitch = GAME.player.pitch;
  }
};

BT.onPlayerDied = function (src) {
  if (!BT.active) return;
  var killer = src && src.type === 'bot' ? src.name : null;
  if (killer) {
    BT.kills[killer] = (BT.kills[killer] || 0) + 1;
    BT.killFeed.unshift({ text: killer + ' defeated ' + GAMERTAG, t: 5 });
  } else {
    BT.killFeed.unshift({ text: GAMERTAG + ' died', t: 5 });
  }
  if (BT.killFeed.length > 5) BT.killFeed.pop();
  BT.spectate = true;
  GAME.battleSpectate = true;
  BT.cam.x = GAME.player.x; BT.cam.y = GAME.player.y + 4; BT.cam.z = GAME.player.z;
  for (var lift2 = 0; lift2 < 40 && BT.world.get(Math.floor(BT.cam.x), Math.floor(BT.cam.y), Math.floor(BT.cam.z)) !== 0; lift2++) BT.cam.y += 1;
  BT.cam.yaw = GAME.player.yaw; BT.cam.pitch = GAME.player.pitch;
};

// ---- bot AI ----
function botTick(e, dt) {
  if (BT.roundState !== 'fight' || e.dead) return;
  var world = BT.world;
  var player = GAME.player;
  e.stateT -= dt;
  if (e.attackCd > 0) e.attackCd -= dt;
  if (e.hurtT > 0) e.hurtT -= dt;

  // pick a target: nearest alive combatant
  var best = null, bestD = 1e9;
  if (!player.dead) {
    var dp = Math.sqrt((player.x - e.x) ** 2 + (player.z - e.z) ** 2);
    if (dp < bestD) { bestD = dp; best = player; }
  }
  for (var i = 0; i < BT.bots.length; i++) {
    var o = BT.bots[i];
    if (o === e || o.dead) continue;
    var d = Math.sqrt((o.x - e.x) ** 2 + (o.z - e.z) ** 2);
    if (d < bestD) { bestD = d; best = o; }
  }
  e.target = best;
  e.targetDist = bestD;

  // flee & eat when low
  if (e.hp <= 6 && e.foodCount > 0 && e.eatT <= 0) {
    e.eatT = 2.5;
    e.foodCount--;
  }
  if (e.eatT > 0) {
    e.eatT -= dt;
    e.hp = Math.min(20, e.hp + dt * 4);
    e.moving = false;
    e.vx *= 0.8; e.vz *= 0.8;
  }

  // choose behavior
  if (e.eatT <= 0) {
    var armed = !!e.weapon;
    if (!armed || (e.targetChest === null && !e.lootedOnce && Math.random() < 0.01)) {
      e.state = 'loot';
    } else if (bestD < 20 || e.provoked) {
      e.state = 'fight';
    } else {
      e.state = 'hunt';
    }
    // find chest if looting
    if (e.state === 'loot') {
      if (!e.targetChest || BT.chestUsed[e.targetChest.key]) {
        e.targetChest = nearestOpenChest(e);
      }
      if (!e.targetChest) { e.state = 'fight'; }
    }
  }

  var speed = 3.3; // human-pace: player walks 4.3, sneaks 1.35 — bots were 4.6 sprint-forever
  e.moving = true;
  if (e.state === 'loot' && e.targetChest) {
    var c = e.targetChest;
    var dcx = c.x + 0.5 - e.x, dcz = c.z + 0.5 - e.z;
    var dc = Math.sqrt(dcx * dcx + dcz * dcz);
    if (dc < 1.6) {
      botOpenChest(e, c);
      e.targetChest = null;
      e.lootedOnce = true;
      e.state = 'fight';
    } else {
      botStep(e, c.x + 0.5, c.z + 0.5, speed, dt, world);
    }
  } else if (e.state === 'fight' && e.target) {
    var tx = e.target.x, tz = e.target.z;
    var dx = tx - e.x, dz = tz - e.z;
    var d2 = Math.sqrt(dx * dx + dz * dz);
    e.yaw = Math.atan2(dx, dz);
    e.headYaw = e.yaw;
    if (d2 > 1.5) {
      // strafe a bit
      if (e.strafeT === undefined || e.strafeT <= 0) { e.strafeDir = Math.random() < 0.5 ? 1 : -1; e.strafeT = 0.6 + Math.random(); }
      e.strafeT -= dt;
      var perpX = dz / (d2 || 1) * e.strafeDir, perpZ = -dx / (d2 || 1) * e.strafeDir;
      botStep(e, tx + perpX * 2.5, tz + perpZ * 2.5, speed, dt, world);
    } else {
      e.vx *= 0.7; e.vz *= 0.7;
      if (e.attackCd <= 0) {
        e.attackCd = 0.9 + Math.random() * 0.4;
        var dmg = e.weapon ? (idef(e.weapon.id).dmg || 3) : 2;
        // reduce by target armor
        if (e.target === player) {
          GAME.hurtPlayer(dmg, e);
        } else {
          var reduced = Math.max(1, Math.round(dmg * (1 - Math.min(0.7, e.target.armorPts * 0.03))));
          Entities.hurt(e.target, reduced, e, 'melee');
        }
      }
    }
  } else if (e.state === 'hunt' && e.target) {
    botStep(e, e.target.x, e.target.z, speed * 0.85, dt, world);
  } else {
    e.moving = false;
    e.vx *= 0.8; e.vz *= 0.8;
  }

  // physics
  e.vy -= 26 * dt;
  var prevGround = e.onGround;
  physMove(world, e, dt);
  if (e.onGround && !prevGround) applyFallDamage(e, 1);
  if (e.inLava) {
    e.lavaT = (e.lavaT || 0) + dt;
    if (e.lavaT > 0.4) { e.lavaT = 0; Entities.hurt(e, 4, null, 'lava'); }
  }
  if (e.hitWall && e.onGround) e.vy = 8.2;
  if (e.y < 0) e.dead = true;
  if (e.dead && !BT.killFeed.some(function (m) { return m.text.indexOf(e.name) >= 0 && m.t > 4.8; })) {
    // death handled by kill hook
  }
}

function nearestOpenChest(e) {
  var best = null, bestD = 1e9;
  for (var i = 0; i < BT.chests.length; i++) {
    var c = BT.chests[i];
    if (BT.chestUsed[c.key]) continue;
    var d = (c.x - e.x) ** 2 + (c.z - e.z) ** 2;
    if (d < bestD) { bestD = d; best = c; }
  }
  return best;
}

function botOpenChest(e, c) {
  var be = BT.world.be[c.key];
  BT.chestUsed[c.key] = true;
  if (!be || !be.items) return;
  var kept = [];
  for (var i = 0; i < be.items.length; i++) {
    var it = be.items[i];
    if (!it) continue;
    var def = idef(it.id);
    if (def.dmg && (!e.weapon || (idef(e.weapon.id).dmg || 0) < def.dmg)) {
      e.weapon = it; // upgrade weapon
    } else if (def.armor && def.armor > e.armorPts) {
      e.armorPts += def.armor; // wear it
    } else if (def.food) {
      e.foodCount += it.n;
    } else if (it.id === iid('golden_apple')) {
      e.hp = Math.min(20, e.hp + 8);
    } else {
      kept.push(it);
    }
  }
  be.items = kept;
  // broadcast flavor (occasionally)
  if (e.weapon && Math.random() < 0.3) {
    BT.killFeed.unshift({ text: e.name + ' found a ' + idef(e.weapon.id).name + '!', t: 4 });
    if (BT.killFeed.length > 5) BT.killFeed.pop();
  }
}

function botStep(e, tx, tz, speed, dt, world) {
  var dx = tx - e.x, dz = tz - e.z;
  var l = Math.sqrt(dx * dx + dz * dz) || 1;
  // lava avoidance: check ahead
  var ax = Math.floor(e.x + dx / l * 1.5), az = Math.floor(e.z + dz / l * 1.5);
  var ahead = world.get(ax, Math.floor(e.y), az);
  var ahead2 = world.get(ax, Math.floor(e.y) - 1, az);
  if (ahead === B.LAVA || ahead2 === B.LAVA) {
    // sidestep
    var t = dx; dx = -dz; dz = t;
  }
  e.vx = dx / l * speed;
  e.vz = dz / l * speed;
  e.yaw = Math.atan2(dx, dz);
  e.headYaw = e.yaw;
  e.pitch = 0;
}

// ---- battle HUD ----
BT.drawHUD = function (ctx, state) {
  // alive + round (top center)
  drawText(ctx, 'ROUND ' + BT.round + ' / ' + BT.maxRounds, 640, 12, { s: 1.8, col: '#c8d0da', align: 'center' });
  drawText(ctx, aliveCombatants() + ' ALIVE', 640, 34, { s: 1.6, col: '#9ae85a', align: 'center' });
  // kill feed (top left, below toasts)
  for (var i = 0; i < BT.killFeed.length; i++) {
    var a = Math.min(1, BT.killFeed[i].t);
    ctx.globalAlpha = a;
    drawText(ctx, BT.killFeed[i].text, 20, 250 + i * 24, { s: 1.7, col: '#e8d8b0' });
    ctx.globalAlpha = 1;
  }
  // scoreboard (right)
  var rows = [];
  for (var n in BT.scores) rows.push({ name: n, wins: BT.scores[n], kills: BT.kills[n] || 0 });
  rows.sort(function (a, b) { return b.wins - a.wins || b.kills - a.kills; });
  var sbH = rows.length * 22 + 14;
  ctx.fillStyle = 'rgba(10,12,16,0.55)';
  ctx.fillRect(1050, 60, 216, sbH);
  for (var r = 0; r < rows.length; r++) {
    var me = rows[r].name === GAMERTAG;
    var col = rows[r].name === GAMERTAG ? '#9ae85a' : (GAME.player.dead && false ? '#6a7078' : '#e8e8f0');
    drawText(ctx, rows[r].name, 1060, 68 + r * 22, { s: 1.5, col: me ? '#9ae85a' : '#d8dee8' });
    drawText(ctx, rows[r].wins + 'w ' + rows[r].kills + 'k', 1256, 68 + r * 22, { s: 1.5, col: '#8a92a0', align: 'right' });
  }
  // countdown
  if (BT.roundState === 'countdown') {
    var n2 = Math.ceil(BT.roundT);
    if (BT.roundT > 0.6) {
      drawText(ctx, '' + n2, 640, 300, { s: 8, col: '#ffe83a', align: 'center' });
    } else {
      drawText(ctx, 'GO!', 640, 300, { s: 8, col: '#7ef23a', align: 'center' });
    }
  }
  // banner
  if (BT.banner) {
    var ba = Math.min(1, BT.banner.t);
    ctx.globalAlpha = ba;
    var dead = GAME.player && GAME.player.dead;
    drawText(ctx, BT.banner.text, 640, dead ? 150 : (BT.banner.big ? 240 : 260), { s: BT.banner.big ? 5 : 3, col: '#ffe83a', align: 'center' });
    ctx.globalAlpha = 1;
  }
  // spectate hint
  if (BT.spectate) {
    drawText(ctx, 'SPECTATING', 640, 100, { s: 2.6, col: '#c8d0da', align: 'center' });
    drawText(ctx, 'WASD + mouse to fly', 640, 130, { s: 1.6, col: '#8a92a0', align: 'center' });
  }
};

window.BT = BT;
window.BattleMainMenu = BattleMainMenu;
window.startBattle = startBattle;

</script>
<script>
// ============================================================
// main.js — boot, input, main loop, state machine, day/night,
// achievements, autosave, camera
// ============================================================
'use strict';

var GAMERTAG = LS.get('mcx.gamertag', 'Player1');
var INPUT = {
  keys: {}, locked: false,
  mouse: [false, false, false],
  dx: 0, dy: 0, wheel: 0,
  jumpPressed: false, attackCd: 0, useCd: 0,
  escGuard: 0
};

var GAME = {
  world: null, player: null, skinIdx: OPTS.skin,
  time: 0, cloudTime: 0, state: 'menu',
  battleActive: false, battleSpectate: false, hidePlayer: false,
  cam3: false, sleepFade: 0, weatherT: 60, thunderT: 0,
  autosaveT: 20, attackHeld: false, bobPhase: 0, bobAmt: 0,
  playerAnim: 0, tutFlags: {}, startT: performance.now()
};

// ---------------- achievements ----------------
var ACH_LIST = [
  { id: 'inventory', name: 'Taking Stock', desc: 'Open your inventory for the first time', pts: 10, icon: 'CHEST' },
  { id: 'wood', name: 'Timber!', desc: 'Punch a block of wood out of a tree', pts: 10, icon: 'LOG' },
  { id: 'planks', name: 'Carpenter', desc: 'Craft wood planks from logs', pts: 10, icon: 'PLANKS' },
  { id: 'table', name: 'Workbench Ready', desc: 'Craft a crafting table', pts: 15, icon: 'CRAFTING' },
  { id: 'tool', name: 'Time To Craft', desc: 'Craft your first tool', pts: 10, icon: 'pickaxe_wood' },
  { id: 'furnace', name: 'Hot Stuff', desc: 'Craft a furnace', pts: 15, icon: 'FURNACE' },
  { id: 'iron', name: 'Acquire Hardware', desc: 'Smelt an iron ingot', pts: 15, icon: 'iron_ingot' },
  { id: 'fish', name: 'Gone Fishing', desc: 'Catch a fish with a fishing rod', pts: 20, icon: 'fish_cooked' },
  { id: 'cake', name: 'The Sweet Truth', desc: 'Bake a cake', pts: 40, icon: 'CAKE' },
  { id: 'alltools', name: 'Fully Equipped', desc: 'Craft one of each tool type', pts: 40, icon: 'axe_iron' },
  { id: 'monster', name: 'Monster Hunter', desc: 'Slay a hostile monster', pts: 20, icon: 'sword_stone' },
  { id: 'leather', name: 'Ranch Hand', desc: 'Pick up leather', pts: 15, icon: 'leather' },
  { id: 'wheat', name: 'Green Thumb', desc: 'Harvest fully-grown wheat', pts: 20, icon: 'wheat' },
  { id: 'bread', name: 'Baker', desc: 'Bake bread', pts: 15, icon: 'bread' },
  { id: 'sleep', name: 'Sweet Dreams', desc: 'Sleep through a night in a bed', pts: 15, icon: 'bed_item' },
  { id: 'diamond', name: 'Shiny!', desc: 'Mine a diamond', pts: 40, icon: 'DIAMOND_ORE' },
  { id: 'armor', name: 'Suit Up', desc: 'Wear a full set of armor', pts: 20, icon: 'chestplate_iron' },
  { id: 'bowkill', name: 'Sniper', desc: 'Kill a monster with an arrow', pts: 20, icon: 'bow' },
  { id: 'tnt', name: 'Demolition Expert', desc: 'Blow something up with TNT', pts: 20, icon: 'TNT' },
  { id: 'last_standing', name: 'Last One Standing', desc: 'Win a round of Battle', pts: 30, icon: 'sword_diamond' }
];

var ACH_DATA = LS.get('mcx.ach', {});
function achUnlocked(id) { return !!ACH_DATA[id]; }
function unlockAch(id) {
  if (ACH_DATA[id]) return;
  ACH_DATA[id] = Date.now();
  LS.set('mcx.ach', ACH_DATA);
  var ach = null;
  for (var i = 0; i < ACH_LIST.length; i++) if (ACH_LIST[i].id === id) ach = ACH_LIST[i];
  if (ach) {
    HUD.toast('Achievement unlocked!', ach.name + '  \u2014  ' + ach.pts + 'G', ach.icon);
    SND.play('achieve');
  }
}
window.ACH_LIST = ACH_LIST;
window.achUnlocked = achUnlocked;
window.unlockAch = unlockAch;

// ---------------- world / game flow ----------------
function showGenScreen(title, startFn) {
  var scr = {};
  scr.prog = 0; scr.label = title; scr.detail = '';
  var started = false;
  scr.update = function () {
    if (!started) {
      started = true;
      var self = this;
      startFn(function (label, f) { self.label = label; self.prog = f; }, function () { UI.pop(); });
    }
  };
  scr.draw = function (ctx) {
    ctx.fillStyle = '#0d0f13';
    ctx.fillRect(0, 0, 1280, 720);
    drawText(ctx, this.label || 'Loading', 640, 320, { s: 3, col: '#e8e8e8', align: 'center' });
    if (this.detail) drawText(ctx, this.detail, 640, 356, { s: 1.8, col: '#8a92a0', align: 'center' });
    uiPanel(ctx, 440, 390, 400, 18);
    ctx.fillStyle = '#7dc242';
    ctx.fillRect(443, 393, 394 * (this.prog || 0), 12);
    drawText(ctx, Math.round((this.prog || 0) * 100) + '%', 640, 420, { s: 1.6, col: '#8a92a0', align: 'center' });
  };
  UI.push(scr);
}

function startWorld(entry) {
  UI.clear();
  showGenScreen('Loading world', function (report, done) {
    var world = new World({
      seed: entry.seed,
      name: entry.name,
      mode: entry.tutorial ? 'tutorial' : entry.mode,
      diff: entry.diff !== undefined ? entry.diff : 2
    });
    var data = loadWorldData(entry.name);
    WG.gen(world, { tutorial: !!entry.tutorial, structures: true }, function (l, f) { report(l, f); }, function () {
      if (data) applyWorldData(world, data);
      startGameWorld(world, data && data.player ? data.player : null);
      done();
    });
  });
}

function startGameWorld(world, playerData) {
  GAME.world = world;
  GAME.player = new Player(world);
  if (playerData) GAME.player.load(playerData);
  GAME.skinIdx = OPTS.skin;
  GAME.state = 'game';
  GAME.battleActive = world.mode === 'battle';
  GAME.tutFlags = {};
  Entities.clear();
  Particles.list = [];
  if (!GAME.battleActive) {
    // initial passive mobs near spawn
    var spawned = 0;
    for (var tries = 0; tries < 60 && spawned < 9; tries++) {
      var a = Math.random() * Math.PI * 2, r = 8 + Math.random() * 42;
      var x = Math.floor(world.spawn.x + Math.cos(a) * r), z = Math.floor(world.spawn.z + Math.sin(a) * r);
      if (x < 2 || z < 2 || x >= world.size - 2 || z >= world.size - 2) continue;
      var y = world.getSurfaceY(x, z);
      if (world.get(x, y, z) === B.GRASS && world.get(x, y + 1, z) === B.AIR) {
        var t = ['cow', 'pig', 'sheep', 'chicken'][(Math.random() * 4) | 0];
        Entities.spawnMob(t, x + 0.5, y + 1, z + 0.5);
        spawned++;
      }
    }
    HUD.msg(world.mode === 'tutorial' ? 'Welcome to the Tutorial World!' : world.name);
  }
  SND.startMusic('game');
}

function quitToTitle() {
  if (GAME.world && GAME.world.mode !== 'battle') {
    saveWorld(GAME.world, GAME.player);
    HUD.msg('');
  }
  if (GAME.world && GAME.world.mode === 'battle') cleanupBattle();
  GAME.world = null;
  GAME.player = null;
  GAME.state = 'menu';
  GAME.battleActive = false;
  GAME.battleSpectate = false;
  Entities.clear();
  UI.clear();
  UI.push(TitleScreen());
  document.exitPointerLock && document.exitPointerLock();
  SND.startMusic('menu');
}

// ---------------- GAME hooks (used by entities/player/ui) ----------------
GAME.hurtPlayer = function (dmg, src) {
  if (!GAME.player) return;
  GAME.player.hurt(dmg, src);
};
GAME.pickupItem = function (item) {
  var p = GAME.player;
  if (!p) return false;
  var ok = p.pickup(item);
  if (ok) {
    var key = idef(item.id).key;
    if (key === 'leather') unlockAch('leather');
  }
  return ok;
};
GAME.addXP = function (n) { if (GAME.player) GAME.player.addXP(n); };
GAME.openChest = function (x, y, z) { UI.push(ChestScreen(x, y, z)); };
GAME.openFurnace = function (x, y, z) { UI.push(FurnaceScreen(x, y, z)); };
GAME.openCrafting = function () { UI.push(CraftingScreen(true)); };
GAME.message = function (t) { HUD.msg(t); };
GAME.sleep = function (player, x, y, z) {
  GAME.hidePlayer = true;
  GAME.sleeping = true;
  player.bedSpawn = { x: x + 0.5, y: y + 1, z: z + 0.5 };
};
GAME.onSignPlaced = function (x, y, z) { UI.push(SignScreen(x, y, z)); };
GAME.onFishCaught = function () { unlockAch('fish'); };
GAME.onAte = function (key) { };
GAME.onArrowHit = function (t) { };
GAME.onBlockMined = function (id, meta) {
  var key = BD[id].key;
  if (key === 'LOG' || key === 'LOG_BIRCH' || key === 'LOG_SPRUCE' || key === 'LOG_JUNGLE') unlockAch('wood');
  if (key === 'DIAMOND_ORE') unlockAch('diamond');
  if (key === 'WHEAT' && meta && meta.stage >= 3) unlockAch('wheat');
};
GAME.onCrafted = function (rec, n) {
  var key = idef(iid(rec.out)).key;
  if (key === 'PLANKS') unlockAch('planks');
  if (key === 'CRAFTING') unlockAch('table');
  if (key === 'FURNACE') unlockAch('furnace');
  if (key === 'CAKE') unlockAch('cake');
  if (key === 'bread') unlockAch('bread');
  var d = idef(iid(rec.out));
  if (d.tool) unlockAch('tool');
  // all tools
  var st = GAME.world.stats;
  st.craftedItems = st.craftedItems || {};
  st.craftedItems[key] = true;
  var need = ['pickaxe', 'axe', 'shovel', 'sword', 'hoe'];
  var have = 0;
  for (var k in st.craftedItems) {
    for (var i = 0; i < need.length; i++) if (k.indexOf(need[i]) === 0) { have++; break; }
  }
  if (have >= 5) unlockAch('alltools');
};
GAME.onSmelted = function (key) {
  if (key === 'iron_ingot') unlockAch('iron');
};
GAME.onAttack = function (e, dmg, crit) {
  HUD.hitmarkerT = 0.18;
};
GAME.onEntityKilled = function (e, from, cause) {
  if (BT.active) { BT.onEntityKilled(e, from); }
  var isHostile = e.type === 'mob' && MOBS[e.mob] && MOBS[e.mob].hostile;
  if (isHostile) {
    if (GAME.world && GAME.world.mode !== 'creative') GAME.world.stats.kills++;
    if (from === GAME.player) {
      unlockAch('monster');
      if (cause === 'arrow') unlockAch('bowkill');
    }
  }
};
GAME.onPlayerDied = function (src) {
  if (BT.active) { BT.onPlayerDied(src); }
};
GAME.onExplosionDrops = function (destroyed, src) {
  unlockAch('tnt');
  var p = GAME.player;
  for (var i = 0; i < destroyed.length; i++) {
    var d = destroyed[i];
    if (!d.drop) continue;
    var def = BD[d.id];
    var drops;
    if (typeof def.drops === 'function') drops = def.drops(Math.random, null);
    else drops = [{ id: def.key, n: 1 }];
    for (var j = 0; j < drops.length; j++) {
      var idn = iid(drops[j].id);
      if (idn < 0) continue;
      var dd = idef(idn);
      Entities.spawnItem({ id: idn, n: drops[j].n, dur: dd.dur }, d.x + 0.5, d.y + 0.5, d.z + 0.5);
    }
  }
};
GAME.onChestClosed = function (be) { };
window.GAME = GAME;

// ---------------- boot ----------------
(function boot() {
  var gameCanvas = document.getElementById('game');
  var uiCanvas = document.getElementById('ui');
  var gameCtx = null, uiCtx = uiCanvas.getContext('2d');
  UI.init(uiCtx);

  // build texture atlas with selected pack
  Tex.pack = OPTS.tex || 'vanilla';
  buildAtlas();

  if (!R.init(gameCanvas)) {
    document.getElementById('boot').innerHTML = 'WebGL is not available in this browser.';
    return;
  }
  document.getElementById('boot').style.display = 'none';

  applyOpts();

  // letterbox scaling
  function resize() {
    var frame = document.getElementById('frame');
    var scale = Math.min(window.innerWidth / 1280, window.innerHeight / 720);
    frame.style.width = (1280 * scale) + 'px';
    frame.style.height = (720 * scale) + 'px';
  }
  window.addEventListener('resize', resize);
  resize();

  // audio unlock on first gesture
  var audioStarted = false;
  function startAudio() {
    if (!audioStarted) {
      audioStarted = true;
      SND.init();
      SND.setVolumes(OPTS.sfx, OPTS.mus);
      if (GAME.state === 'menu') SND.startMusic('menu');
      else SND.startMusic('game');
    }
    // also recover if the browser suspended the context (tab was hidden)
    if (SND.ctx && SND.ctx.state === 'suspended') SND.ctx.resume();
  }
  window.addEventListener('mousedown', startAudio);
  window.addEventListener('keydown', startAudio);
  document.addEventListener('visibilitychange', function () {
    if (!document.hidden) startAudio();
  });

  // ---------------- input ----------------
  function canvasXY(e) {
    var r = uiCanvas.getBoundingClientRect();
    return [(e.clientX - r.left) / r.width * 1280, (e.clientY - r.top) / r.height * 720];
  }

  window.addEventListener('keydown', function (ev) {
    var k = ev.code || ev.key;
    // prevent page scroll / browser shortcuts used by the game
    if (['Space', 'Tab', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'F3'].indexOf(k) >= 0) ev.preventDefault();
    if (ev.repeat) { INPUT.keys[k] = true; return; }
    INPUT.keys[k] = true;
    if (k === 'Space') INPUT.jumpPressed = true;

    // Esc that exited pointer lock is handled by pointerlockchange
    if (k === 'Escape' && performance.now() - INPUT.escGuard < 250) return;

    if (UI.active()) {
      UI.onKey(ev.key, ev);
      return;
    }
    if (GAME.state !== 'game') return;

    var player = GAME.player;
    switch (k) {
      case 'KeyE':
        UI.push(InventoryScreen());
        unlockAch('inventory');
        break;
      case 'KeyQ':
        if (player.heldItem) {
          var d = player.dir();
          var drop = { id: player.heldItem.id, n: 1, dur: player.heldItem.dur };
          Entities.spawnItem(drop, player.x + d[0], player.eyeY() - 0.2, player.z + d[2], d[0] * 6, 2.5, d[2] * 6);
          player.consumeHeld(1);
        }
        break;
      case 'KeyF': case 'F5':
        GAME.cam3 = !GAME.cam3;
        break;
      case 'F3':
        OPTS.fps = !OPTS.fps; saveOpts();
        break;
      case 'Digit1': case 'Digit2': case 'Digit3': case 'Digit4': case 'Digit5':
      case 'Digit6': case 'Digit7': case 'Digit8': case 'Digit9':
        player.sel = +k.slice(5) - 1;
        player.equipT = 0;
        HUD.itemNameT = 2;
        break;
      case 'Escape':
        UI.push(PauseScreen());
        break;
    }
  });

  window.addEventListener('keyup', function (ev) {
    INPUT.keys[ev.code || ev.key] = false;
  });

  document.addEventListener('pointerlockchange', function () {
    var wasLocked = INPUT.locked;
    INPUT.locked = document.pointerLockElement === gameCanvas;
    if (wasLocked && !INPUT.locked) INPUT.escGuard = performance.now();
    if (!INPUT.locked && GAME.state === 'game' && !UI.active()) {
      UI.push(PauseScreen());
    }
  });

  window.addEventListener('mousemove', function (ev) {
    if (INPUT.locked) {
      INPUT.dx += ev.movementX;
      INPUT.dy += ev.movementY;
    } else {
      var p = canvasXY(ev);
      UI.onMouseMove(p[0], p[1]);
    }
  });

  window.addEventListener('mousedown', function (ev) {
    ev.preventDefault();
    if (UI.active()) {
      UI.onClick(ev.button);
      return;
    }
    if (GAME.state !== 'game') return;
    if (!INPUT.locked) {
      gameCanvas.requestPointerLock && gameCanvas.requestPointerLock();
      return;
    }
    // gameplay clicks
    var player = GAME.player;
    if (player.dead) {
      if (!BT.active && player.respawnT <= 0 && ev.button === 0) player.respawn();
      return;
    }
    if (BT.spectate) return;
    if (ev.button === 0) {
      // attack entity or start mining
      if (INPUT.attackCd <= 0 && player.attackEntity(GAME.world)) {
        INPUT.attackCd = 0.28;
        INPUT.attackHeld = false;
      } else {
        INPUT.attackHeld = true;
      }
    } else if (ev.button === 2) {
      rightClickAction();
    }
  });

  window.addEventListener('mouseup', function (ev) {
    if (ev.button === 0) { INPUT.attackHeld = false; GAME.player && (GAME.player.breaking = null); }
    if (ev.button === 2) {
      var player = GAME.player;
      if (player && player.bowCharge >= 0) player.releaseBow(GAME.world);
    }
  });

  window.addEventListener('contextmenu', function (ev) { ev.preventDefault(); });

  window.addEventListener('wheel', function (ev) {
    if (UI.active()) { UI.onWheel(ev.deltaY > 0 ? 1 : -1); return; }
    if (GAME.state === 'game' && GAME.player && !GAME.player.dead) {
      var d = ev.deltaY > 0 ? 1 : -1;
      GAME.player.sel = (GAME.player.sel + d + 9) % 9;
      GAME.player.equipT = 0;
      HUD.itemNameT = 2;
    }
  }, { passive: true });

  function rightClickAction() {
    var player = GAME.player, world = GAME.world;
    if (!player || player.dead) return;
    player.swingT = 0;
    var target = player.targetBlock(world);
    // 1) interact with block
    if (target && player.interact(world, target)) return;
    // 2) use held item (food, bow, rod)
    if (player.useHeld(world, INPUT)) return;
    // 3) place block
    if (target && player.heldItem) player.placeBlock(world, target);
  }
  window.rightClickAction = rightClickAction;

  // ---------------- main loop ----------------
  var lastT = performance.now();
  var accum = 0;

  function frame() {
    requestAnimationFrame(frame);
    var now = performance.now();
    var dt = Math.min(0.1, (now - lastT) / 1000);
    lastT = now;
    GAME.time += dt;
    GAME.cloudTime += dt;
    if (INPUT.attackCd > 0) INPUT.attackCd -= dt;

    UI.update(dt);
    HUD.update(dt);

    var playing = GAME.state === 'game' && GAME.world && GAME.player;
    if (playing) {
      tickGame(dt);
    } else if (MENU.ready) {
      MENU.camYaw -= dt * 0.045;
    }

    renderFrame(dt);
  }

  function tickGame(dt) {
    var world = GAME.world, player = GAME.player;
    var uiBlocked = UI.blocksGame();

    if (!uiBlocked) {
      // ------- look -------
      if (INPUT.locked && !player.dead && !BT.spectate) {
        var sens = 0.0026 * OPTS.sens;
        // mouse right (dx>0) must turn the view RIGHT: yaw convention
        // forward = (-sin yaw, 0, -cos yaw), so yaw must DECREASE
        player.yaw -= INPUT.dx * sens;
        // pitch > 0 looks down in this engine: mouse up (dy<0) must lower pitch
        player.pitch += (OPTS.invY ? -1 : 1) * INPUT.dy * sens;
        player.pitch = Math.max(-1.55, Math.min(1.55, player.pitch));
      }
      if (BT.spectate && INPUT.locked) {
        BT.cam.yaw -= INPUT.dx * 0.003;
        BT.cam.pitch = Math.max(-1.5, Math.min(1.5, BT.cam.pitch + (OPTS.invY ? -1 : 1) * INPUT.dy * 0.003));
      }
      INPUT.dx = 0; INPUT.dy = 0;

      // ------- move -------
      var input = {
        fwd: !!INPUT.keys['KeyW'], back: !!INPUT.keys['KeyS'],
        left: !!INPUT.keys['KeyA'], right: !!INPUT.keys['KeyD'],
        jump: !!INPUT.keys['Space'], jumpPressed: INPUT.jumpPressed,
        sneak: !!INPUT.keys['ShiftLeft'] || !!INPUT.keys['ShiftRight'],
        sprint: !!INPUT.keys['ControlLeft'] || !!INPUT.keys['ControlRight']
      };
      player.sneaking = input.sneak && player.onGround;
      if (BT.spectate) {
        // player frozen; keep physics minimal
      } else {
        player.tick(dt, input, world);
      }
      INPUT.jumpPressed = false;

      // respawn handling (not during battle rounds)
      if (player.dead && !BT.active && player.respawnT <= 0 && INPUT.keys['Space']) {
        player.respawn();
      }

      // ------- mining -------
      if (INPUT.attackHeld && !player.dead && !BT.spectate) {
        var target = player.targetBlock(world);
        if (target) {
          if (GAME.world.mode === 'creative') {
            // instant break in creative
            var def = BD[target.id];
            if (def.hard >= 0) {
              Particles.blockBreak(target.id, target.x, target.y, target.z);
              SND.play('dig_' + def.sound, { vol: 0.6 });
              player.breakBlock(world, target, def);
            }
          } else {
            player.tickDig(dt, world, target);
          }
        } else player.breaking = null;
      }

      // ------- entities -------
      Entities.tick(dt, world, player);
      Particles.update(dt, world);

      // ------- world systems -------
      world.tickFurnaces(dt);
      world.tickFluids();
      world.tickGravity();
      world.randomTicks(player.x, player.z);
      world.time += dt * 20;
      world.stats.playtime += dt;

      // armor achievement
      if (player.armor[0] && player.armor[1] && player.armor[2] && player.armor[3]) unlockAch('armor');

      // sleeping
      if (GAME.sleeping) {
        GAME.sleepFade = Math.min(1, GAME.sleepFade + dt * 0.8);
        if (GAME.sleepFade >= 1) {
          world.time = Math.floor(world.time / 24000) * 24000 + 24000 + 6500;
          GAME.sleeping = false;
          unlockAch('sleep');
          setTimeout(function () { }, 0);
        }
      } else GAME.sleepFade = Math.max(0, GAME.sleepFade - dt * 1.4);

      // weather
      GAME.weatherT -= dt;
      if (GAME.weatherT <= 0) {
        if (world.rain) {
          world.rain = false; world.thunder = false;
          GAME.weatherT = 120 + Math.random() * 240;
        } else {
          world.rain = Math.random() < 0.3;
          GAME.weatherT = world.rain ? 60 + Math.random() * 90 : 180;
        }
      }
      if (world.rain && world.thunder === false && Math.random() < dt * 0.02) {
        world.thunder = true;
        SND.play('thunder');
        setTimeout(function () { if (world) world.thunder = false; }, 2500);
      }

      // rain ambience
      if (world.rain && Math.random() < dt * 1.2) SND.play('swim', { vol: 0.06 });

      // battle
      if (BT.active) BT.tick(dt);

      // tutorial hints
      if (world.mode === 'tutorial' && !GAME.tutFlags.welcome) {
        GAME.tutFlags.welcome = true;
        HUD.toast('Tutorial', 'Follow the stone path to each station!');
      }
      if (world.mode === 'tutorial' && !GAME.tutFlags.craft && world.stats.mined > 3) {
        GAME.tutFlags.craft = true;
        HUD.toast('Tip', 'Press E to open your recipe book');
      }

      // autosave
      GAME.autosaveT -= dt;
      if (GAME.autosaveT <= 0) {
        GAME.autosaveT = 25;
        if (world.mode !== 'battle') saveWorld(world, player);
      }

      // view bobbing
      var speed2 = Math.sqrt(player.vx * player.vx + player.vz * player.vz);
      if (player.onGround && speed2 > 0.5) {
        GAME.bobPhase += dt * speed2 * 1.6;
        GAME.bobAmt = Math.min(1, GAME.bobAmt + dt * 6);
        GAME.playerAnim += dt * speed2 * 2.2;
      } else {
        GAME.bobAmt = Math.max(0, GAME.bobAmt - dt * 8);
      }
    } else {
      INPUT.dx = 0; INPUT.dy = 0;
      // world keeps rendering behind pause; furnaces pause too (LCE paused everything)
    }
  }

  function cameraState() {
    var player = GAME.player, world = GAME.world;
    var bobY = Math.sin(GAME.bobPhase * 2) * 0.05 * GAME.bobAmt;
    var bobX = Math.cos(GAME.bobPhase) * 0.03 * GAME.bobAmt;
    var eyeY = player.eyeY() + bobY;
    if (GAME.sleeping) eyeY = player.y + 0.6;
    var cam = { x: player.x + bobX, y: eyeY, z: player.z, yaw: player.yaw, pitch: player.pitch };
    if (BT.spectate) {
      cam = { x: BT.cam.x, y: BT.cam.y, z: BT.cam.z, yaw: BT.cam.yaw, pitch: BT.cam.pitch };
    } else if (GAME.cam3 && !player.dead) {
      var d = player.dir();
      var back = 4;
      // clip against blocks
      var hit = world.raycast(player.x, eyeY, player.z, -d[0], -d[1], -d[2], back, false);
      if (hit) back = Math.max(0.5, hit.dist - 0.3);
      cam.x = player.x - d[0] * back;
      cam.y = eyeY - d[1] * back;
      cam.z = player.z - d[2] * back;
    }
    return cam;
  }

  function renderFrame(dt) {
    var state;
    if (GAME.state === 'game' && GAME.world && GAME.player) {
      var player = GAME.player;
      var cam = cameraState();
      var target = null;
      if (!player.dead && !BT.spectate) target = player.targetBlock(GAME.world);
      // sign look
      var lookSign = null;
      if (target && target.id === B.SIGN) {
        var be = GAME.world.be[target.x + ',' + target.y + ',' + target.z];
        if (be && be.text) lookSign = be;
      }
      // held light
      var lY = Math.min(127, Math.floor(player.eyeY()));
      var lsky = GAME.world.skyAt(Math.floor(player.x), lY, Math.floor(player.z)) / 15;
      var lblk = GAME.world.blkAt(Math.floor(player.x), lY, Math.floor(player.z)) / 15;
      state = {
        world: GAME.world, cam: cam,
        entities: Entities.list,
        particles: Particles,
        time: GAME.time, cloudTime: GAME.cloudTime,
        brightness: OPTS.bright,
        held: player.inv[player.sel],
        swing: 1 - player.swingT,
        equipAnim: 1 - player.equipT,
        target: target,
        breaking: player.breaking,
        thirdPerson: GAME.cam3,
        playerEnt: (GAME.cam3 && !player.dead) ? {
          x: player.x, y: player.y, z: player.z,
          yaw: player.yaw + Math.PI, headYaw: player.yaw + Math.PI,
          pitch: player.pitch, model: 'player' + (GAME.skinIdx || 0),
          moving: GAME.bobAmt > 0.3, _anim: GAME.playerAnim,
          hurtT: player.hurtFlash, eating: player.eatT > 0
        } : null,
        showFps: OPTS.fps,
        sleepFade: GAME.sleepFade,
        lookSign: lookSign,
        skinIdx: GAME.skinIdx,
        handBob: Math.sin(GAME.bobPhase * 2) * 0.02 * GAME.bobAmt,
        heldLight: Math.max(0.25, Math.max(lblk, lsky * 0.9))
      };
      if (state.playerEnt) state.entities = Entities.list.concat([state.playerEnt]);
      // chunk streaming
      R.updateChunks(GAME.world, cam.x, cam.z, 7);
    } else {
      // menu panorama
      if (!MENU.ready) { return; }
      state = {
        world: MENU.world,
        cam: { x: MENU.camX, y: MENU.camY, z: MENU.camZ, yaw: MENU.camYaw, pitch: -0.14 },
        entities: [], particles: Particles,
        time: GAME.time, cloudTime: GAME.cloudTime,
        brightness: OPTS.bright, held: undefined, target: null, showFps: OPTS.fps
      };
      R.updateChunks(MENU.world, MENU.camX, MENU.camZ, 5);
    }
    R.frame(state, dt);
    // HUD on the UI canvas
    uiCtx.clearRect(0, 0, 1280, 720);
    if (GAME.state === 'game' && GAME.world) {
      HUD.draw(uiCtx, {
        player: GAME.player, world: GAME.world, time: GAME.time,
        target: state.target, cam3: GAME.cam3,
        lookSign: state.lookSign, sleepFade: GAME.sleepFade, showFps: OPTS.fps
      });
    }
    if (UI.active()) UI.draw();
  }

  // ---------------- go! ----------------
  UI.push(BootScreen(function () {
    // place menu camera somewhere scenic
    var w = MENU.world;
    var cx = w.size / 2, cz = w.size / 2;
    var y = w.getSurfaceY(cx | 0, cz | 0);
    MENU.camX = cx + 0.5; MENU.camY = y + 14; MENU.camZ = cz + 0.5;
    MENU.camYaw = 0;
    UI.clear();
    UI.push(TitleScreen());
    SND.startMusic('menu');
  }));

  requestAnimationFrame(frame);
})();

</script>
</body>
</html>
