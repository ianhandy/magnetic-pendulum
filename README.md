# Magnetic Pendulum — Fractal Basin Explorer

Interactive WebGL visualization of magnetic pendulum fractal basins of attraction. A pendulum swings above magnets — depending on its starting position, it settles on a different magnet. The boundary between these regions forms stunning fractal patterns.

## Features

- **GPU-accelerated** — WebGL 2 fragment shader computes the basin map in real-time
- **8 presets** — Classic, Low Damp, Heavy, Quad, Pentagon, Hex, Chaos, Delicate
- **2-6 magnets** — each configuration produces unique fractal geometries
- **Draggable magnets** — reposition magnets and watch the fractal reshape instantly
- **Path tracing** — click anywhere to simulate and visualize the pendulum's trajectory
- **5 color palettes** — FunForrest, Ember, Ocean, Neon, Mono
- **Adjustable physics** — damping, gravity, magnet strength, pendulum height
- **Zoom control** — explore the fractal at different scales
- **PNG export** — save the current view as an image
- **Touch support** — works on mobile devices

## How It Works

A pendulum bob hangs above a plane containing magnets. The bob experiences:
- **Gravity** pulling it back to center (restoring force)
- **Magnetic attraction** from each magnet below
- **Damping** from friction

Depending on its starting position, the pendulum spirals into one of the magnets. Mapping each starting position to a color (which magnet captures it) reveals fractal boundaries — regions of extreme sensitivity to initial conditions.

## Run

Open `index.html` in any modern browser. No build tools or dependencies required.

## License

MIT
