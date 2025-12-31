<template>
  <main class="end-page">
    <canvas id="fireworks-canvas"></canvas>

    <div class="top-decor" aria-hidden="true">
      <div class="roof-structure">
        <div class="roof-tiles"></div>
        <div class="roof-beam"></div>
        <div class="roof-end-left"></div>
        <div class="roof-end-right"></div>
      </div>
      <div class="lantern-container l1">
        <div class="lantern">
          <div class="lantern-string"></div>
          <div class="lantern-cap"></div>
          <div class="lantern-body"></div>
          <div class="lantern-tassel"></div>
        </div>
      </div>
      <div class="lantern-container l2">
        <div class="lantern">
          <div class="lantern-string"></div>
          <div class="lantern-cap"></div>
          <div class="lantern-body"></div>
          <div class="lantern-tassel"></div>
        </div>
      </div>
      <div class="lantern-container l3">
        <div class="lantern">
          <div class="lantern-string"></div>
          <div class="lantern-cap"></div>
          <div class="lantern-body"></div>
          <div class="lantern-tassel"></div>
        </div>
      </div>
    </div>

    <div class="message">
      <div class="led-text">イベントは終了しました。</div>
      <div class="led-text">後ほどまたお越しください。</div>
    </div>
  </main>
</template>

<script setup lang="ts">
import { onMounted } from 'vue';

// Page meta (Nuxt 3)
definePageMeta({
  title: 'イベントは終了しました'
})

onMounted(() => {
  // --- Canvas Effects ---
  window.requestAnimFrame = ( function() {
    return window.requestAnimationFrame ||
          window.webkitRequestAnimationFrame ||
          window.mozRequestAnimationFrame ||
          function( callback ) {
            window.setTimeout( callback, 1000 / 60 );
          };
  })();

  var canvas = document.getElementById( 'fireworks-canvas' ) as HTMLCanvasElement,
      ctx = canvas.getContext( '2d' ),
      cw = window.innerWidth,
      ch = window.innerHeight,
      fireworks = [],
      particles = [],
      petals = [],
      hue = 120,
      limiterTotal = 5,
      limiterTick = 0,
      timerTotal = 30, // Even Faster fireworks
      timerTick = 0,
      mousedown = false,
      mx,
      my;

  canvas.width = cw;
  canvas.height = ch;

  function random( min, max ) {
    return Math.random() * ( max - min ) + min;
  }

  function calculateDistance( p1x, p1y, p2x, p2y ) {
    var xDistance = p1x - p2x,
        yDistance = p1y - p2y;
    return Math.sqrt( Math.pow( xDistance, 2 ) + Math.pow( yDistance, 2 ) );
  }

  // --- Firework Constructor ---
  function Firework( sx, sy, tx, ty ) {
    this.x = sx; this.y = sy;
    this.sx = sx; this.sy = sy;
    this.tx = tx; this.ty = ty;
    this.distanceToTarget = calculateDistance( sx, sy, tx, ty );
    this.distanceTraveled = 0;
    this.coordinates = [];
    this.coordinateCount = 3;
    while( this.coordinateCount-- ) { this.coordinates.push( [ this.x, this.y ] ); }
    this.angle = Math.atan2( ty - sy, tx - sx );
    this.speed = 1.8;
    this.acceleration = 1.04;
    this.brightness = random( 50, 70 );
    this.targetRadius = 1;
  }

  Firework.prototype.update = function( index ) {
    this.coordinates.pop();
    this.coordinates.unshift( [ this.x, this.y ] );
    if( this.targetRadius < 8 ) { this.targetRadius += 0.3; } else { this.targetRadius = 1; }
    this.speed *= this.acceleration;
    var vx = Math.cos( this.angle ) * this.speed,
        vy = Math.sin( this.angle ) * this.speed;
    this.distanceTraveled = calculateDistance( this.sx, this.sy, this.x + vx, this.y + vy );
    if( this.distanceTraveled >= this.distanceToTarget ) {
      createParticles( this.tx, this.ty );
      fireworks.splice( index, 1 );
    } else {
      this.x += vx;
      this.y += vy;
    }
  }

  Firework.prototype.draw = function() {
    ctx.beginPath();
    ctx.moveTo( this.coordinates[ this.coordinates.length - 1][ 0 ], this.coordinates[ this.coordinates.length - 1][ 1 ] );
    ctx.lineTo( this.x, this.y );
    ctx.strokeStyle = 'hsl(' + hue + ', 100%, ' + this.brightness + '%)';
    ctx.stroke();
    ctx.beginPath();
    ctx.stroke();
  }

  // --- Particle Constructor ---
  function Particle( x, y ) {
    this.x = x; this.y = y;
    this.coordinates = [];
    this.coordinateCount = 5;
    while( this.coordinateCount-- ) { this.coordinates.push( [ this.x, this.y ] ); }
    this.angle = random( 0, Math.PI * 2 );
    this.speed = random( 1, 18 );
    this.friction = 0.95;
    this.gravity = 0.6;
    this.hue = random( hue - 20, hue + 20 );
    this.brightness = random( 50, 80 );
    this.alpha = 1;
    this.decay = random( 0.0075, 0.009 );
  }

  Particle.prototype.update = function( index ) {
    this.coordinates.pop();
    this.coordinates.unshift( [ this.x, this.y ] );
    this.speed *= this.friction;
    this.x += Math.cos( this.angle ) * this.speed;
    this.y += Math.sin( this.angle ) * this.speed + this.gravity;
    this.alpha -= this.decay;
    if( this.alpha <= this.decay ) { particles.splice( index, 1 ); }
  }

  Particle.prototype.draw = function() {
    ctx. beginPath();
    ctx.moveTo( this.coordinates[ this.coordinates.length - 1 ][ 0 ], this.coordinates[ this.coordinates.length - 1 ][ 1 ] );
    ctx.lineTo( this.x, this.y );
    ctx.strokeStyle = 'hsla(' + this.hue + ', 100%, ' + this.brightness + '%, ' + this.alpha + ')';
    ctx.stroke();
  }
  
  function createParticles( x, y ) {
    var particleCount = 100;
    while( particleCount-- ) { particles.push( new Particle( x, y ) ); }
  }

  // --- Petal Constructor ---
  function Petal(x, y) {
    this.x = x;
    this.y = y;
    this.size = random(3, 7);
    this.fallSpeed = random(1.2, 2.2);
    this.sway = Math.random() * Math.PI;
    this.swaySpeed = Math.random() * 0.02;
    this.rotation = Math.random() * Math.PI;
    this.rotationSpeed = (Math.random() - 0.5) * 0.01;
  }

  Petal.prototype.update = function() {
    this.y += this.fallSpeed;
    this.sway += this.swaySpeed;
    this.rotation += this.rotationSpeed;

    if (this.y > ch + this.size) {
      this.y = -this.size - 20;
      this.x = Math.random() * cw;
    }
  }

  Petal.prototype.draw = function() {
    ctx.save();
    ctx.translate(this.x + Math.sin(this.sway) * this.size, this.y);
    ctx.rotate(this.rotation);
    ctx.fillStyle = `rgba(255, 183, 197, ${0.7 + Math.sin(this.sway) * 0.3})`;
    ctx.beginPath();
    for (let i = 0; i < 5; i++) {
        ctx.moveTo(0, 0);
        ctx.bezierCurveTo(this.size * 0.5, this.size * 0.5, this.size, this.size * 1.2, 0, this.size * 1.5);
        ctx.bezierCurveTo(-this.size, this.size * 1.2, -this.size * 0.5, this.size * 0.5, 0, 0);
        ctx.rotate( (Math.PI * 2) / 5 );
    }
    ctx.fill();
    ctx.beginPath();
    ctx.arc(0, 0, this.size / 3, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(255, 255, 153, 0.8)';
    ctx.fill();
    ctx.restore();
  }

  function createPetals() {
    var petalCount = 60;
    while(petalCount--) {
        petals.push(new Petal(Math.random() * cw, Math.random() * ch));
    }
  }

  // --- Main Loop ---
  function loop() {
    requestAnimFrame( loop );
    hue += 0.5;
    ctx.globalCompositeOperation = 'destination-out';
    ctx.fillStyle = 'rgba(0, 0, 0, 0.5)';
    ctx.fillRect( 0, 0, cw, ch );
    ctx.globalCompositeOperation = 'lighter';
    
    var i = fireworks.length;
    while( i-- ) { fireworks[ i ].draw(); fireworks[ i ].update( i ); }
    var j = particles.length;
    while( j-- ) { particles[ j ].draw(); particles[ j ].update( j ); }
    var k = petals.length;
    while( k-- ) { petals[ k ].draw(); petals[ k ].update(); }
    
    if( timerTick >= timerTotal ) {
      if( !mousedown ) {
        fireworks.push( new Firework( cw / 4, ch, random( 0, cw ), random( 0, ch / 2 ) ) );
        fireworks.push( new Firework( cw * 3 / 4, ch, random( 0, cw ), random( 0, ch / 2 ) ) );
        timerTick = 0;
      }
    } else {
      timerTick++;
    }
    
    if( limiterTick >= limiterTotal ) {
      if( mousedown ) {
        fireworks.push( new Firework( cw / 2, ch, mx, my ) );
        limiterTick = 0;
      }
    } else {
      limiterTick++;
    }
  }

  // --- Event Listeners ---
  canvas.addEventListener( 'mousemove', function( e ) {
    mx = e.pageX - canvas.offsetLeft;
    my = e.pageY - canvas.offsetTop;
  });
  canvas.addEventListener( 'mousedown', function( e ) {
    e.preventDefault();
    mousedown = true;
  });
  canvas.addEventListener( 'mouseup', function( e ) {
    e.preventDefault();
    mousedown = false;
  });
  window.addEventListener('resize', function(){
      cw = window.innerWidth;
      ch = window.innerHeight;
      canvas.width = cw;
      canvas.height = ch;
  });

  createPetals();
  loop();
});
</script>

<style scoped>
html, body, #__nuxt, main.end-page { height: 100%; }
.end-page {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding: 2rem;
  background-color: #0f172a;
  background-image: linear-gradient(rgba(0,0,0,0.55), rgba(0,0,0,0.35)), url('/background.png');
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  background-attachment: scroll;
  position: relative;
  overflow: hidden;
}

#fireworks-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

/* Final Traditional Wooden Frame */
.top-decor {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 25vh;
  min-height: 240px;
  pointer-events: none;
  z-index: 5;
}
.roof-structure {
  width: 100%;
  height: 100%;
  position: relative;
}
.roof-beam {
  position: absolute;
  top: 40px;
  left: -5%;
  width: 110%;
  height: 35px;
  background: #3a2211;
  background-image: linear-gradient(to bottom, #5a4231, #2a1201);
  box-shadow: 0 4px 15px rgba(0,0,0,0.5), inset 0 2px 1px #5a4231, inset 0 -2px 1px #1a0a00;
  border-radius: 2px;
}
.roof-tiles {
  position: absolute;
  top: 15px;
  left: -5%;
  width: 110%;
  height: 30px;
  background-image: repeating-radial-gradient(circle at 25px 30px, #441c0c 0, #441c0c 25px, transparent 25px, transparent 50px);
  background-size: 50px 50px;
  border-bottom: 2px solid #1a0a00;
}
.roof-corner-left, .roof-corner-right {
  position: absolute;
  top: 15px;
  width: 120px;
  height: 120px;
  background: #3a2211;
  box-shadow: -2px 2px 8px rgba(0,0,0,0.4);
}
.roof-corner-left {
  left: -20px;
  border-radius: 0 0 80% 0;
}
.roof-corner-right {
  right: -20px;
  border-radius: 0 0 0 80%;
}
.roof-corner-left::before, .roof-corner-right::before {
  content: '';
  position: absolute;
  width: 100%;
  height: 100%;
  background-image: repeating-radial-gradient(circle at 100% 100%, #441c0c 0, #441c0c 25px, transparent 25px, transparent 50px),
                    linear-gradient(to bottom, #4a3221, #2a1201);
  background-size: 50px 30px, 100% 100%;
  z-index: 1;
}
.roof-corner-left::before {
  border-radius: 0 0 80% 0;
}
.roof-corner-right::before {
  border-radius: 0 0 0 80%;
}


.lantern-container {
  position: absolute;
  top: 75px; /* Adjusted to hang from the new frame */
  transform-origin: top center;
  animation: swing 5s ease-in-out infinite;
}
.lantern {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.lantern-string {
  width: 2px;
  height: 20px;
  background: #443322;
}
.lantern-cap {
  width: 40px;
  height: 10px;
  background: #1a110c;
  border-radius: 4px 4px 0 0;
}
.lantern-body {
  width: 80px;
  height: 100px;
  background: radial-gradient(circle at 50% 50%, #ffdd88, #d40000 80%);
  border-radius: 45% 45% 35% 35%;
  position: relative;
  box-shadow: 0 0 25px 5px rgba(255, 100, 0, 0.35);
  animation: flicker 3s ease-in-out infinite;
}
.lantern-tassel {
  width: 4px;
  height: 30px;
  background: #ffc400;
  margin-top: -5px;
  position: relative;
}
.lantern-tassel::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 10px;
  height: 10px;
  background: #d40000;
  border-radius: 50%;
}

.l1 { left: 15%; animation-delay: -0.5s; }
.l2 { left: 50%; transform: translateX(-50%) scale(0.9); animation-duration: 6s; }
.l3 { left: 85%; transform: translateX(-100%); animation-delay: -0.2s; animation-duration: 4s;}

@keyframes swing {
  0%, 100% { transform: rotate(-2deg); }
  50% { transform: rotate(2deg); }
}
.l2 {
  animation-name: swing2;
}
@keyframes swing2 {
  0%, 100% { transform: translateX(-50%) scale(0.9) rotate(-1deg); }
  50% { transform: translateX(-50%) scale(0.9) rotate(1deg); }
}

@keyframes flicker {
  0%, 100% { box-shadow: 0 0 25px 5px rgba(255, 100, 0, 0.35); }
  50% { box-shadow: 0 0 30px 8px rgba(255, 100, 0, 0.5); }
}


.message {
  text-align: center;
  color: #fff;
  padding: 2rem 1.5rem;
  width: 100%;
  max-width: 960px;
  margin: 0 1rem;
  position: relative;
  z-index: 10;
}

.led-text {
  font-size: 3.5rem;
  line-height: 1.4;
  font-weight: 800;
  position: relative;
  display: block;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background: linear-gradient(90deg, #ff0040, #ff8a00, #ffd900, #00e676, #00e5ff, #3b82f6, #b300ff);
  background-size: 300% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: rainbow-scroll 3s linear infinite;
  text-shadow:
    0 0 5px rgba(255,0,64,0.8),
    0 0 15px rgba(59,130,246,0.6),
    0 0 25px rgba(179,0,255,0.4);
}

.led-text:last-child {
  margin-top: 1rem;
}

@keyframes rainbow-scroll {
  0% { background-position: 0% 50%; }
  100% { background-position: 150% 50%; }
}

@media (max-width: 768px) {
  .led-text { font-size: 2.8rem; }
}

@media (max-width: 640px) {
  .led-text { font-size: 2rem; }
  .top-decor { height: 15vh; }
  .l1 { left: 5%; }
  .l3 { left: 95%; }
}
</style>