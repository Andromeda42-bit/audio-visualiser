# Audio Visualizer

A circular audio visualizer inspired by the appearance of a black hole (i hope it looks like one, i tried)
<img width="822" height="800" alt="Screenshot 2026-12-22 234140" src="https://github.com/user-attachments/assets/fd7c33cd-33f0-4f2f-a1f2-ae8e7b102b2f" />


## Features

- Audio bars are arranged in a circle around a central black hole
- Bar lengths change according to the audio frequencies
- Bars transition from purple to pink depending on the intensity
- Upload and play your own audio files

## Built With

- HTML
- CSS 
- JavaScript
- Web Audio API
- HTML Canvas API 

## How It Works

The project uses the Web Audio API to analyse the audio being played.

1. An `AudioContext` creates the audio processing environment
2. An `AnalyserNode` extracts frequency information from the audio
3. `getByteFrequencyData()` retrieves frequency values
4. JavaScript uses these values to calculate the length and colour of each bar
5. Canvas draws the bars around the central black hole
6. `requestAnimationFrame()` continuously updates the visualization

The bars use trigonometry (`Math.sin()` and `Math.cos()`) to calculate their positions around the circle

## How to Run

Visit the site: https://andromeda42-bit.github.io/audio-visualiser/
