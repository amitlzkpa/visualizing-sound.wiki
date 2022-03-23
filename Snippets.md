## ThreeJS

### Basic threejs scene
```
let container, renderer, scene, camera, controls;

function init() {
  container = document.getElementById("threeContainer");
  renderer = new THREE.WebGLRenderer();
  container.appendChild(renderer.domElement);
  renderer.setSize(container.clientWidth, container.clientHeight);
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(
    40,
    container.clientWidth / container.clientHeight,
    1,
    10000
  );
  camera.position.set(2300, 2100, 1600);
  controls = new OrbitControls(camera, renderer.domElement);
  scene.add(new THREE.AmbientLight(0x222222));
  let light = new THREE.DirectionalLight(0xffffff, 2);
  light.position.set(3000, 2000, 1000);
  scene.add(light);
  scene.add(new THREE.AxesHelper(20));
  window.addEventListener("resize", onWindowResize, false);
}

function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}

function onWindowResize() {
  camera.aspect = container.clientWidth / container.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(container.clientWidth, container.clientHeight);
}

init();
animate();
```

### Add lights to threejs scene  
```
scene.add(new THREE.AmbientLight(0x222222));
let light = new THREE.DirectionalLight(0xffffff, 2);
light.position.set(3000, 2000, 1000);
scene.add(light);
```

### Add a red cube to the scene  
```
let cube = new THREE.Mesh(
  new THREE.BoxGeometry(1200, 1200, 1200, 1, 1, 1),
  new THREE.MeshStandardMaterial({ color: 0xff0000 })
);
scene.add(cube);
```

### Add particles to scene
```

function average(arr){
  let sum = 0;
  for(let i=0; i<arr.length; i++){
    sum += parseInt( arr[i], 10 );
  }
  return sum/arr.length;
}


let R = 0.89;
let G = 0.62;
let B = 0.17;
let size = 4000;
let sources = [
  new THREE.Vector3(-300, 0, 500),
  new THREE.Vector3(800, 0, -300),
  new THREE.Vector3(400, 400, 100)
];
let avgPeriod: 20;


let particleCount = 80000;
let particleSystem = null;


let frequencies = Array(3).fill(0);
let waveLengths;

let amplitudes = Array(3).fill(0);

let sampleDistance;
let waveSampleDistance;
let cumulAmplitude;
  
let prevLowsArr;
let prevMidsArr;
let prevHigsArr;

function init() {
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
}
```

### Update particles
```
function updateParticles() {

  if(!prevLowsArr) {
    prevLowsArr = Array(config.avgPeriod).fill(0);
    prevMidsArr = Array(config.avgPeriod).fill(0);
    prevHigsArr = Array(config.avgPeriod).fill(0);
  }

  prevLowsArr.shift();
  prevLowsArr.push(audFreqs["lowFreqArray"][0]);

  prevMidsArr.shift();
  prevMidsArr.push(audFreqs["midFreqArray"][0]);

  prevHigsArr.shift();
  prevHigsArr.push(audFreqs["higFreqArray"][0]);

  frequencies[0] = average(prevLowsArr) / 20;
  frequencies[1] = average(prevMidsArr) / 20;
  frequencies[2] = average(prevHigsArr) / 20;

  waveLengths = frequencies.map(f => config.size/f);

  for(let i=0; i<config.particleCount; i++) {
    p = particleSystem.geometry.vertices[i];
    waveLengths.forEach((wv, idx) => {
      sampleDistance = config.sources[idx].distanceTo(p);
      waveSampleDistance = sampleDistance % wv;
      amplitudes[idx] = Math.sin((waveSampleDistance/wv) * Math.PI * 2);
    });
    cumulAmplitude = amplitudes.reduce((a, b) => a + b)/amplitudes.length;
    
    c = (cumulAmplitude > 0.4) ? 1 : 0;
    // c = 1 - cumulAmplitude;
    particleSystem.geometry.colors[i] = new THREE.Color(c * config.R,
                                                        c * config.G,
                                                        c * config.B);
  }
  particleSystem.geometry.colorsNeedUpdate = true;

}

```

<details>
<summary>Full scene setup</summary>

#### HTML

index.html
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>Visualizing Sound</title>
    <style>
      html,
      body {
        height: 100%;
        margin: 0px;
        display: flex;
        flex-direction: column;
        font-family: courier;
      }
    </style>
  </head>
  <body>
    <div style="padding: 10px;">
      Visualizing Sound
    </div>
    <div id="threeContainer" style="flex: 1; width: 100%;" />
  </body>
  <script src="/app.js" type="module"></script>
</html>

```

#### Javascript

app.js
```
import * as THREE from "https://cdn.skypack.dev/three@0.124.0/build/three.module.js";
import { OrbitControls } from "https://cdn.skypack.dev/three@0.124.0/examples/jsm/controls/OrbitControls.js";

let container, renderer, scene, camera, controls;

function init() {
  container = document.getElementById("threeContainer");
  renderer = new THREE.WebGLRenderer();
  container.appendChild(renderer.domElement);
  renderer.setSize(container.clientWidth, container.clientHeight);
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(
    40,
    container.clientWidth / container.clientHeight,
    1,
    10000
  );
  camera.position.set(2300, 2100, 1600);
  controls = new OrbitControls(camera, renderer.domElement);
  scene.add(new THREE.AmbientLight(0x222222));
  let light = new THREE.DirectionalLight(0xffffff, 2);
  light.position.set(3000, 2000, 1000);
  scene.add(light);
  scene.add(new THREE.AxesHelper(20));
  window.addEventListener("resize", onWindowResize, false);
}

function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}

function onWindowResize() {
  camera.aspect = container.clientWidth / container.clientHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(container.clientWidth, container.clientHeight);
}

init();
animate();

// --------------------------------------

let cube = new THREE.Mesh(
  new THREE.BoxGeometry(1200, 1200, 1200, 1, 1, 1),
  new THREE.MeshStandardMaterial({ color: 0xff0000 })
);
scene.add(cube);

```

</details>

## WebAudio API

### Play an audio file from URL (async)

```
let audioSrcURL = "<YOUR-AUDIO-SRC-URL>";
let audioContext = new AudioContext();
let resp = await fetch(audioSrcURL, { responseType: "arraybuffer" });
let audio = await resp.arrayBuffer();
let buffer = await audioContext.decodeAudioData(audio);
let audioSouceNode = audioContext.createBufferSource();
audioSouceNode.buffer = buffer;
audioSouceNode.connect(audioContext.destination);
audioSouceNode.start(0);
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

## Misc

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
