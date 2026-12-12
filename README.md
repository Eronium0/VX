# VX

A music analysis program capable of producing customizable visualizations.

## Tech Stack
 
| Part | Tool |
|---|---|
| Language / build | C++ · CMake · vcpkg |
| Window + OpenGL | GLFW + glad (OpenGL 3.3+/4.x) |
| Math | glm |
| UI / customization | Dear ImGui |
| Audio playback | miniaudio |
| Textures | stb_image |
| Visuals | GLSL shaders (loaded from files, hot-reload) |
| Audio analysis | Python (librosa + numpy), offline: stems/MIDI → JSON |
| Video export | Raw frames piped into ffmpeg |
 
## Architecture
 
```
stems / MIDI ──► Python analysis ──► song.json (kick, bass, full signals over time)
                                          │
                                          ▼
          signals ──► visualization layers (each renders to its own FBO)
                                          │
                                          ▼
                     compositor + transitions ──► screen / ffmpeg
```
 
- **Signals** drive **layers** via user-defined mappings (signal → layer → parameter).
- **Live mode:** time comes from audio playback.
- **Export mode:** time comes from the frame number (`frame / fps`) for frame-perfect video.
 
## Roadmap
 
1. **Skeleton:** window, ImGui panel, fullscreen shader quad, shader hot-reload
2. **Audio + data:** play track with miniaudio, load analysis JSON, sample signals at current time
3. **First visual:** ripple/droplet simulation (ping-pong FBOs) triggered by kick hits
4. **Layers + compositor:** each visualization renders to its own FBO; blend with transitions
5. **Mapping UI + presets:** ImGui panels for signal → layer mappings, save/load JSON presets
6. **Export mode:** frame-driven time, pipe frames to ffmpeg
7. **More visuals:** feedback trails, fluid, GPU particles, raymarching, reaction-diffusion