## Setting up analyser  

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