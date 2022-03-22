
### Basic nodejs server  
```
const http = require('http');

const requestListener = function (req, res) {
  res.writeHead(200);
  res.end('Hello, World!');
}

const server = http.createServer(requestListener);
server.listen(8080);
```

### Basic threejs scene
```
let renderer, scene, camera, controls;

function init() {
    renderer = new THREE.WebGLRenderer();
    renderer.setSize( window.innerWidth, window.innerHeight );
    document.body.appendChild( renderer.domElement );
    
    
    scene = new THREE.Scene();
    camera = new THREE.PerspectiveCamera( 40, window.innerWidth / window.innerHeight, 1, 10000 );
    camera.position.set( 20, 20, 20 );
    controls = new THREE.OrbitControls( camera, renderer.domElement );
    
    scene.add( new THREE.AmbientLight( 0x222222 ) );
    let light = new THREE.DirectionalLight( 0xffffff, 1 );
    light.position.set( -20, 40, 0 );
    scene.add( light );
    scene.add( new THREE.AxesHelper( 20 ) );
    
    window.addEventListener( 'resize', onWindowResize, false );
}

function animate() {
    requestAnimationFrame( animate );
    renderer.render( scene, camera );
}

function onWindowResize(){
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize( window.innerWidth, window.innerHeight );
}


init();
animate();
```

### Add lights to threejs scene  
```
scene.add(new THREE.AmbientLight(0xffffff));
let light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(-20, 40, 0);
scene.add(light);
```

### Add a threejs sphere to the scene  
```
let geometry = new THREE.SphereGeometry(400, 32, 32);
let material = new THREE.MeshBasicMaterial({
  color: 0xffff00,
  wireframe: true
});
let sphere = new THREE.Mesh(geometry, material);
scene.add(sphere);
```

### Add a polar array of threejs spheres  
```
for (let j = 1; j < 6; j++) {
  for (let i = 0; i < 24; i++) {
    let geometry = new THREE.SphereGeometry(40, 4, 4);
    let material = new THREE.MeshBasicMaterial({
      color: 0xffff00,
      wireframe: true
    });
    let sphere = new THREE.Mesh(geometry, material);
    let r = i / 24;
    sphere.position.x = Math.cos(r * Math.PI * 2) * (200 * j);
    sphere.position.z = Math.sin(r * Math.PI * 2) * (200 * j);
    scene.add(sphere);
  }
}
```

### Setting up analyser  

```
let audioContext;
let analyser;
let gainNode;
let audioIsLoaded = false;
let ARR_SIZE = 16;
let array = new Uint8Array(ARR_SIZE * ARR_SIZE);
let lowFreqArray = new Uint8Array(ARR_SIZE * ARR_SIZE);
let midFreqArray = new Uint8Array(ARR_SIZE * ARR_SIZE);
let higFreqArray = new Uint8Array(ARR_SIZE * ARR_SIZE);
let FREQOBJ = {};
FREQOBJ['allFreqArray'] = array;
FREQOBJ['lowFreqArray'] = lowFreqArray;
FREQOBJ['midFreqArray'] = midFreqArray;
FREQOBJ['higFreqArray'] = higFreqArray;
let firstBrk = 86;
let secondBrk = 170;
let lowIdx, midIdx, higIdx;












await this.wait(2000);
audioContext = new AudioContext();
let src = this.audioSource;
let sourceIsStream = !!src.stream;
let audioSouceNode;


if (sourceIsStream) {
  await this.wait(2000);
  audioSouceNode = audioContext.createMediaStreamSource(src.stream);
} else {
  let resp = await this.$api.get(src.source, { responseType: 'arraybuffer' });
  let audio = resp.data;
  let buffer = await audioContext.decodeAudioData(audio);
  audioSouceNode = audioContext.createBufferSource();
  audioSouceNode.buffer = buffer;
}




gainNode = audioContext.createGain();
gainNode.gain.setValueAtTime(this.$store.state.isMuted ? 0 : 1, audioContext.currentTime);



audioSouceNode.connect(gainNode);
analyser = audioContext.createAnalyser();
analyser.fftSize = 512;
audioSouceNode.connect(analyser);
analyser.connect(gainNode);
gainNode.connect(audioContext.destination);


if (!sourceIsStream) {
  audioSouceNode.start(0);
}


if(this.$store.state.isPlaying || sourceIsStream) {
  audioContext.resume();
} else {
  audioContext.suspend();
}


audioIsLoaded = true;







// updateViz
lowIdx = 0;
midIdx = 0;
higIdx = 0;
analyser.getByteFrequencyData(array);
for(let p=0; p<array.length; p++) {
  if (array[p] < firstBrk) { lowFreqArray[lowIdx] = array[p]; lowIdx++; }
  else if (array[p] > secondBrk) { higFreqArray[higIdx] = array[p]; higIdx++; }
  else { midFreqArray[midIdx] = array[p]; midIdx++; }
}
vizObjInstance.renderFrame(FREQOBJ);
```

### Add particles to scene
```
let particles = new THREE.Geometry();
let pMaterial = new THREE.PointsMaterial({ size: 2, vertexColors: THREE.VertexColors });

for (let p = 0; p < config.particleCount; p++) {

  let pRat = p / config.particleCount;

  let r = pRat * config.size;

  let phi = Math.random() * Math.PI,
      theta = Math.random() * Math.PI;
  let pX = r * Math.sin(phi) * Math.cos(theta),
      pZ = r * Math.cos(phi),
      pY = r * Math.sin(phi) * Math.sin(theta),
      particle = new THREE.Vector3(pX, pY, pZ);

  particles.vertices.push(particle);
  let col = new THREE.Color(config.R, config.G, config.B);
  particles.colors.push(col);
}

particleSystem = new THREE.Points(particles, pMaterial);

scene.add(particleSystem);

setInterval(updateParticles, 200);
```
