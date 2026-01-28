# Damped-Harmonic-Oscillator-Simulator

This project demonstrates a Python implementation of **damped harmonic oscillators** using **numerical integration** with `scipy.integrate.odeint`.

The program simulates the **motion of a damped harmonic oscillator** for different damping factors, illustrating **underdamped, critically damped, and overdamped** behaviors. The results are visualized as **position vs. time plots**.

## Features
- **Object-Oriented Design**: Implements an `Oscillator` class and a solver class `ODESolver`.
- **ODE Solving**: Uses `odeint` to integrate the coupled first-order differential equations for position and velocity.
- **Flexible Damping Simulation**: Supports multiple damping factors in a single run.
- **Visualization**: Plots position vs. time graphs using `GraphRoutines`.
- **Educational**: Highlights the differences between underdamped, critically damped, and overdamped systems.

## Classes
- **Oscillator**: Stores mass, spring constant, and damping factor.
- **ODESolver**: Provides a static method `solve()` to compute the time evolution of position and velocity using a custom ODE function.
- **GraphRoutines**: Provides a static method `plot()` to visualize the results.
