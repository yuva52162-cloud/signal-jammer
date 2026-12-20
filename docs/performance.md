# Performance

The game uses one animation frame loop and a single 960×540 Canvas. CSS scales the canvas while simulation coordinates stay stable. Particle effects are short-lived and removed after their lifetime. There are no runtime dependencies.