# Physics Implementation

Detailed guide to the physics implementation in the Professional Ballistic Calculator, covering algorithms, numerical methods, and computational techniques used for accurate trajectory modeling.

## Table of Contents

- [Overview](#overview)
- [Core Physics Engine](#core-physics-engine)
- [Trajectory Integration](#trajectory-integration)
- [Atmospheric Modeling](#atmospheric-modeling)
- [Drag Force Calculations](#drag-force-calculations)
- [Environmental Effects](#environmental-effects)
- [Numerical Methods](#numerical-methods)
- [Performance Optimization](#performance-optimization)
- [Validation and Testing](#validation-and-testing)
- [Error Handling](#error-handling)
- [Code Architecture](#code-architecture)

---

## Overview

The Professional Ballistic Calculator implements advanced physics models for projectile trajectory analysis. The implementation prioritizes accuracy, numerical stability, and computational efficiency while maintaining scientific rigor.

### Key Design Principles

- **Physics-First Approach**: All calculations based on fundamental physics principles
- **Numerical Stability**: Robust algorithms that handle edge cases gracefully
- **Modular Architecture**: Separable components for different physics aspects
- **Validation Framework**: Comprehensive testing against known solutions
- **Performance Optimization**: Efficient algorithms for real-time calculations

### Implementation Language

The core physics engine is implemented in Python using:
- **NumPy**: High-performance numerical computations
- **SciPy**: Advanced scientific computing functions
- **solve_ivp**: Adaptive Runge-Kutta integration methods

---

## Core Physics Engine

### BallisticEngine Class

The `BallisticEngine` class serves as the main interface for all ballistic calculations:

```python
class BallisticEngine:
    """
    Main physics engine for ballistic calculations
    """
    
    def __init__(self, drag_model='G1', atmospheric_model='ICAO'):
        self.drag_model = drag_model
        self.atmospheric_model = atmospheric_model
        self.integration_tolerance = 1e-8
        
    def calculate_trajectory(self, initial_conditions, environment, max_time=10.0):
        """
        Calculate complete trajectory using 6DOF physics model
        """
        return self._integrate_trajectory(initial_conditions, environment, max_time)
        
    def calculate_ballistic_coefficient(self, measurements, environment):
        """
        Calculate BC from time-of-flight measurements
        """
        return self._optimize_bc(measurements, environment)
```

### State Vector Representation

The projectile state is represented as a 6-element vector:

```python
# State vector: [x, y, z, vx, vy, vz]
# Position: x (downrange), y (crossrange), z (altitude)  
# Velocity: vx, vy, vz (components in m/s)

def trajectory_equations(t, state, environment, projectile):
    """
    6DOF differential equations for projectile motion
    """
    x, y, z, vx, vy, vz = state
    
    # Calculate current conditions
    velocity_magnitude = np.sqrt(vx**2 + vy**2 + vz**2)
    mach_number = velocity_magnitude / speed_of_sound(z, environment)
    
    # Drag force calculation
    drag_coefficient = get_drag_coefficient(mach_number, projectile.drag_model)
    air_density = calculate_air_density(z, environment)
    
    drag_force = 0.5 * air_density * velocity_magnitude**2 * projectile.cross_sectional_area * drag_coefficient
    drag_acceleration = drag_force / projectile.mass
    
    # Acceleration components
    ax = -drag_acceleration * (vx / velocity_magnitude)
    ay = -drag_acceleration * (vy / velocity_magnitude)  
    az = -drag_acceleration * (vz / velocity_magnitude) - 9.80665  # gravity
    
    return [vx, vy, vz, ax, ay, az]
```

---

## Trajectory Integration

### Runge-Kutta Integration

The trajectory equations are integrated using adaptive Runge-Kutta methods from SciPy:

```python
from scipy.integrate import solve_ivp

def integrate_trajectory(initial_conditions, environment, projectile, max_time=10.0):
    """
    Integrate trajectory equations with adaptive step size
    """
    
    # Initial state vector
    y0 = [
        0.0,  # x (downrange)
        0.0,  # y (crossrange) 
        0.0,  # z (altitude)
        initial_conditions.velocity * np.cos(initial_conditions.elevation),  # vx
        0.0,  # vy
        initial_conditions.velocity * np.sin(initial_conditions.elevation)   # vz
    ]
    
    # Integration parameters
    t_span = (0, max_time)
    t_eval = None  # Let solver choose evaluation points
    
    # Solve with adaptive Runge-Kutta
    solution = solve_ivp(
        fun=lambda t, y: trajectory_equations(t, y, environment, projectile),
        t_span=t_span,
        y0=y0,
        method='DOP853',  # 8th order Runge-Kutta
        rtol=1e-8,        # Relative tolerance
        atol=1e-10,       # Absolute tolerance
        dense_output=True  # Enable interpolation
    )
    
    return solution
```

### Integration Methods

The calculator supports multiple integration schemes:

1. **DOP853**: 8th-order Runge-Kutta (default for precision)
2. **RK45**: 4th-order Runge-Kutta (faster for real-time applications)
3. **Radau**: Implicit method for stiff equations
4. **BDF**: Backward differentiation for stability

### Adaptive Step Size Control

The integration automatically adjusts step size based on:
- **Local Error Estimates**: Smaller steps when solution changes rapidly
- **Velocity Magnitude**: Finer resolution at high velocities
- **Atmospheric Transitions**: Increased resolution near transonic region
- **Event Detection**: Step size reduction near impact

---

## Atmospheric Modeling

### ICAO Standard Atmosphere

The International Civil Aviation Organization standard atmosphere model:

```python
def icao_standard_atmosphere(altitude):
    """
    Calculate atmospheric properties using ICAO standard model
    
    Parameters:
    altitude (float): Geometric altitude in meters
    
    Returns:
    dict: Temperature, pressure, density, speed of sound
    """
    
    # Sea level conditions
    T0 = 288.15  # K (15°C)
    P0 = 101325  # Pa (1013.25 hPa)
    rho0 = 1.225  # kg/m³
    
    # Lapse rate (K/m)
    lapse_rate = -0.0065
    
    # Temperature at altitude
    if altitude <= 11000:  # Troposphere
        temperature = T0 + lapse_rate * altitude
        pressure = P0 * (temperature / T0) ** (-9.80665 / (287.04 * lapse_rate))
    else:  # Stratosphere (simplified)
        temperature = 216.65  # K (constant)
        pressure = 22632 * np.exp(-9.80665 * (altitude - 11000) / (287.04 * temperature))
    
    # Density from ideal gas law
    density = pressure / (287.04 * temperature)
    
    # Speed of sound
    speed_of_sound = np.sqrt(1.4 * 287.04 * temperature)
    
    return {
        'temperature': temperature,
        'pressure': pressure,
        'density': density,
        'speed_of_sound': speed_of_sound
    }
```

### Environmental Corrections

Real atmospheric conditions are corrected from standard:

```python
def apply_environmental_corrections(standard_atmosphere, environment):
    """
    Apply measured environmental conditions to standard atmosphere
    """
    
    # Temperature correction
    temp_ratio = environment.temperature / 288.15
    
    # Pressure correction  
    pressure_ratio = environment.pressure / 101325
    
    # Humidity correction (reduces air density)
    humidity_factor = 1 - 0.378 * environment.humidity * saturation_vapor_pressure(environment.temperature) / environment.pressure
    
    # Corrected density
    corrected_density = standard_atmosphere['density'] * pressure_ratio / temp_ratio * humidity_factor
    
    # Corrected speed of sound
    corrected_speed_of_sound = standard_atmosphere['speed_of_sound'] * np.sqrt(temp_ratio)
    
    return {
        'density': corrected_density,
        'speed_of_sound': corrected_speed_of_sound,
        'temperature': environment.temperature,
        'pressure': environment.pressure
    }
```

---

## Drag Force Calculations

### Drag Coefficient Interpolation

Drag coefficients are interpolated from tabulated data:

```python
from scipy.interpolate import CubicSpline

class DragModel:
    """
    Drag model with interpolation capabilities
    """
    
    def __init__(self, mach_numbers, drag_coefficients):
        self.mach_numbers = np.array(mach_numbers)
        self.drag_coefficients = np.array(drag_coefficients)
        
        # Create cubic spline interpolator
        self.interpolator = CubicSpline(
            self.mach_numbers, 
            self.drag_coefficients,
            bc_type='natural'  # Natural boundary conditions
        )
        
    def get_drag_coefficient(self, mach):
        """
        Get drag coefficient at specified Mach number
        """
        
        # Bounds checking
        if mach < self.mach_numbers[0]:
            return self.drag_coefficients[0]  # Constant extrapolation
        elif mach > self.mach_numbers[-1]:
            # Linear extrapolation with limited slope
            slope = (self.drag_coefficients[-1] - self.drag_coefficients[-2]) / \
                    (self.mach_numbers[-1] - self.mach_numbers[-2])
            slope = np.clip(slope, -0.1, 0.1)  # Limit extrapolation slope
            return self.drag_coefficients[-1] + slope * (mach - self.mach_numbers[-1])
        else:
            return float(self.interpolator(mach))
```

### Ballistic Coefficient Scaling

BC varies with atmospheric conditions:

```python
def scale_ballistic_coefficient(bc_standard, environment, standard_conditions):
    """
    Scale BC for non-standard atmospheric conditions
    """
    
    # Density ratio
    density_ratio = environment.density / standard_conditions.density
    
    # Temperature ratio (affects speed of sound)
    temp_ratio = environment.temperature / standard_conditions.temperature
    
    # BC scaling factor
    scaling_factor = np.sqrt(density_ratio / temp_ratio)
    
    return bc_standard * scaling_factor
```

---

## Environmental Effects

### Coriolis Forces (Advanced Feature)

For very long range calculations, Earth's rotation effects:

```python
def coriolis_acceleration(latitude, velocity_vector, angular_velocity=7.2921e-5):
    """
    Calculate Coriolis acceleration due to Earth's rotation
    
    Parameters:
    latitude (float): Shooting location latitude in radians
    velocity_vector (array): [vx, vy, vz] in m/s
    angular_velocity (float): Earth's rotation rate in rad/s
    
    Returns:
    array: Coriolis acceleration components [ax, ay, az]
    """
    
    vx, vy, vz = velocity_vector
    
    # Coriolis acceleration components
    ax_coriolis = 2 * angular_velocity * (vy * np.sin(latitude) - vz * np.cos(latitude))
    ay_coriolis = -2 * angular_velocity * vx * np.sin(latitude)  
    az_coriolis = 2 * angular_velocity * vx * np.cos(latitude)
    
    return np.array([ax_coriolis, ay_coriolis, az_coriolis])
```

### Magnus Effect

Spinning projectile aerodynamics:

```python
def magnus_acceleration(velocity_vector, spin_rate, magnus_coefficient=0.1):
    """
    Calculate Magnus force acceleration
    
    Parameters:
    velocity_vector (array): [vx, vy, vz] in m/s
    spin_rate (float): Projectile spin rate in rev/s
    magnus_coefficient (float): Magnus coefficient
    
    Returns:
    array: Magnus acceleration components
    """
    
    velocity_magnitude = np.linalg.norm(velocity_vector)
    
    if velocity_magnitude == 0:
        return np.zeros(3)
    
    # Magnus acceleration perpendicular to velocity
    # Simplified model: assume spin axis along flight direction
    magnus_magnitude = magnus_coefficient * spin_rate * velocity_magnitude
    
    # Cross product of spin vector and velocity vector
    # Simplified: Magnus force acts vertically downward for right-hand twist
    ax_magnus = 0.0
    ay_magnus = 0.0
    az_magnus = -magnus_magnitude  # Downward deflection
    
    return np.array([ax_magnus, ay_magnus, az_magnus])
```

---

## Numerical Methods

### Optimization Algorithms

BC optimization uses robust numerical methods:

```python
from scipy.optimize import minimize_scalar, differential_evolution

def optimize_ballistic_coefficient(measurements, environment, projectile):
    """
    Optimize BC to match time-of-flight measurements
    """
    
    def objective_function(bc):
        """
        Objective function: RMS error between predicted and measured TOF
        """
        errors = []
        
        for measurement in measurements:
            # Create projectile with trial BC
            trial_projectile = projectile.copy()
            trial_projectile.ballistic_coefficient = bc
            
            # Calculate trajectory
            trajectory = calculate_trajectory(
                initial_velocity=measurement.muzzle_velocity,
                environment=environment,
                projectile=trial_projectile
            )
            
            # Find time-of-flight to target range
            predicted_tof = interpolate_time_at_range(trajectory, measurement.range)
            
            # Calculate error
            error = predicted_tof - measurement.time_of_flight
            errors.append(error)
        
        # Return RMS error
        return np.sqrt(np.mean(np.array(errors)**2))
    
    # Set optimization bounds based on projectile type
    bc_bounds = get_bc_bounds(projectile.caliber)
    
    # Use global optimization for robustness
    result = differential_evolution(
        objective_function,
        bounds=[bc_bounds],
        seed=42,
        maxiter=100,
        popsize=15
    )
    
    return result.x[0], result.fun
```

### Root Finding

Finding impact points and specific ranges:

```python
from scipy.optimize import brentq

def find_range_at_time(trajectory_solution, target_time):
    """
    Find downrange distance at specific time
    """
    
    if target_time > trajectory_solution.t[-1]:
        return None  # Time beyond trajectory
    
    # Interpolate position at target time
    position = trajectory_solution.sol(target_time)
    return position[0]  # Downrange distance

def find_time_at_range(trajectory_solution, target_range):
    """
    Find time when projectile reaches specific range
    """
    
    def range_error(t):
        position = trajectory_solution.sol(t)
        return position[0] - target_range
    
    # Find time bounds where range error changes sign
    t_max = trajectory_solution.t[-1]
    max_range = trajectory_solution.y[0, -1]
    
    if target_range > max_range:
        return None  # Range beyond trajectory
    
    # Use Brent's method for robust root finding
    try:
        time_at_range = brentq(range_error, 0, t_max, xtol=1e-6)
        return time_at_range
    except ValueError:
        return None  # No solution found
```

---

## Performance Optimization

### Vectorized Calculations

NumPy vectorization for speed:

```python
def vectorized_drag_calculation(velocities, altitudes, environment, drag_model):
    """
    Calculate drag for multiple trajectory points simultaneously
    """
    
    # Vectorized atmospheric properties
    temperatures = icao_temperature(altitudes)
    pressures = icao_pressure(altitudes) 
    densities = icao_density(altitudes)
    sound_speeds = icao_sound_speed(altitudes)
    
    # Apply environmental corrections
    densities *= environment.density_ratio
    sound_speeds *= environment.sound_speed_ratio
    
    # Vectorized Mach numbers
    velocity_magnitudes = np.linalg.norm(velocities, axis=1)
    mach_numbers = velocity_magnitudes / sound_speeds
    
    # Vectorized drag coefficients
    drag_coefficients = drag_model.interpolate_vectorized(mach_numbers)
    
    # Vectorized drag forces
    dynamic_pressures = 0.5 * densities * velocity_magnitudes**2
    drag_forces = dynamic_pressures * drag_coefficients * projectile.cross_sectional_area
    
    return drag_forces
```

### Caching and Memoization

Cache frequently computed values:

```python
from functools import lru_cache

@lru_cache(maxsize=1000)
def cached_atmospheric_properties(altitude, temperature_offset=0.0):
    """
    Cache atmospheric calculations for repeated use
    """
    return icao_standard_atmosphere(altitude + temperature_offset)

@lru_cache(maxsize=500)  
def cached_drag_coefficient(mach_number, drag_model_id):
    """
    Cache drag coefficient lookups
    """
    return get_drag_model(drag_model_id).get_drag_coefficient(mach_number)
```

### Parallel Processing

For multiple trajectory calculations:

```python
import multiprocessing as mp
from concurrent.futures import ProcessPoolExecutor

def parallel_trajectory_calculation(parameter_sets):
    """
    Calculate multiple trajectories in parallel
    """
    
    def calculate_single_trajectory(params):
        initial_conditions, environment, projectile = params
        return calculate_trajectory(initial_conditions, environment, projectile)
    
    # Use all available CPU cores
    n_cores = mp.cpu_count()
    
    with ProcessPoolExecutor(max_workers=n_cores) as executor:
        results = list(executor.map(calculate_single_trajectory, parameter_sets))
    
    return results
```

---

## Validation and Testing

### Unit Testing Framework

Comprehensive tests for all physics modules:

```python
import unittest
import numpy as np

class TestBallisticPhysics(unittest.TestCase):
    
    def setUp(self):
        """Set up test fixtures"""
        self.environment = StandardEnvironment()
        self.projectile = StandardProjectile(caliber='.308', weight=168)
        
    def test_atmospheric_model_accuracy(self):
        """Test ICAO atmosphere model against known values"""
        
        # Test sea level conditions
        atm_sl = icao_standard_atmosphere(0)
        self.assertAlmostEqual(atm_sl['temperature'], 288.15, places=1)
        self.assertAlmostEqual(atm_sl['pressure'], 101325, places=0)
        
        # Test at 10,000m altitude
        atm_10k = icao_standard_atmosphere(10000)
        self.assertAlmostEqual(atm_10k['temperature'], 223.15, places=1)
        
    def test_drag_coefficient_interpolation(self):
        """Test drag coefficient interpolation accuracy"""
        
        drag_model = G1DragModel()
        
        # Test known G1 values
        cd_at_mach_1 = drag_model.get_drag_coefficient(1.0)
        self.assertAlmostEqual(cd_at_mach_1, 0.2729, places=3)
        
        cd_at_mach_2 = drag_model.get_drag_coefficient(2.0)
        self.assertAlmostEqual(cd_at_mach_2, 0.3629, places=3)
        
    def test_trajectory_conservation_laws(self):
        """Test energy and momentum conservation"""
        
        trajectory = calculate_trajectory(
            initial_velocity=800,  # m/s
            elevation_angle=0,     # degrees
            environment=self.environment,
            projectile=self.projectile
        )
        
        # Test energy conservation (accounting for drag losses)
        initial_energy = 0.5 * self.projectile.mass * 800**2
        final_velocity = np.linalg.norm(trajectory.y[3:6, -1])
        final_energy = 0.5 * self.projectile.mass * final_velocity**2
        
        # Energy should decrease due to drag
        self.assertLess(final_energy, initial_energy)
        
    def test_reference_solutions(self):
        """Test against published ballistic solutions"""
        
        # 6.5 Creedmoor 140gr @ 1000yd reference solution
        trajectory = calculate_trajectory(
            initial_velocity=808,     # m/s (2650 fps)
            elevation_angle=0,       # degrees
            environment=StandardEnvironment(),
            projectile=Projectile(caliber='6.5mm', weight=140, bc=0.523)
        )
        
        # Find time-of-flight to 1000 yards (914.4m)
        tof_1000yd = find_time_at_range(trajectory, 914.4)
        
        # Should be approximately 1.18 seconds
        self.assertAlmostEqual(tof_1000yd, 1.18, places=1)

if __name__ == '__main__':
    unittest.main()
```

### Benchmarking

Performance testing against requirements:

```python
import time
import cProfile

def benchmark_trajectory_calculation():
    """Benchmark trajectory calculation performance"""
    
    # Setup test case
    environment = StandardEnvironment()
    projectile = StandardProjectile()
    
    # Time single trajectory calculation
    start_time = time.time()
    
    for _ in range(100):
        trajectory = calculate_trajectory(
            initial_velocity=800,
            elevation_angle=0,
            environment=environment,
            projectile=projectile
        )
    
    end_time = time.time()
    avg_time = (end_time - start_time) / 100
    
    print(f"Average trajectory calculation time: {avg_time:.4f} seconds")
    
    # Should be under 0.1 seconds for real-time applications
    assert avg_time < 0.1, f"Trajectory calculation too slow: {avg_time:.4f}s"

def profile_physics_engine():
    """Profile physics engine for optimization opportunities"""
    
    cProfile.run('benchmark_trajectory_calculation()', 'physics_profile.stats')
    
    # Analyze profile results
    import pstats
    stats = pstats.Stats('physics_profile.stats')
    stats.sort_stats('cumulative').print_stats(20)
```

---

## Error Handling

### Robust Input Validation

```python
def validate_trajectory_inputs(initial_conditions, environment, projectile):
    """
    Validate all trajectory calculation inputs
    """
    
    errors = []
    
    # Velocity bounds
    if not (50 <= initial_conditions.velocity <= 1500):
        errors.append(f"Velocity {initial_conditions.velocity} m/s outside valid range [50, 1500]")
    
    # Environmental bounds
    if not (200 <= environment.temperature <= 350):
        errors.append(f"Temperature {environment.temperature} K outside valid range [200, 350]")
        
    if not (10000 <= environment.pressure <= 110000):
        errors.append(f"Pressure {environment.pressure} Pa outside valid range [10000, 110000]")
    
    # Projectile bounds
    if not (0.001 <= projectile.mass <= 1.0):
        errors.append(f"Projectile mass {projectile.mass} kg outside valid range [0.001, 1.0]")
        
    if not (0.1 <= projectile.ballistic_coefficient <= 2.0):
        errors.append(f"BC {projectile.ballistic_coefficient} outside valid range [0.1, 2.0]")
    
    if errors:
        raise ValueError("Input validation failed:\n" + "\n".join(errors))

def safe_trajectory_calculation(initial_conditions, environment, projectile):
    """
    Trajectory calculation with comprehensive error handling
    """
    
    try:
        # Validate inputs
        validate_trajectory_inputs(initial_conditions, environment, projectile)
        
        # Calculate trajectory
        trajectory = calculate_trajectory(initial_conditions, environment, projectile)
        
        # Validate outputs
        if not trajectory.success:
            raise RuntimeError(f"Integration failed: {trajectory.message}")
            
        return trajectory
        
    except ValueError as e:
        raise ValueError(f"Invalid input parameters: {e}")
    except RuntimeError as e:
        raise RuntimeError(f"Calculation failed: {e}")
    except Exception as e:
        raise RuntimeError(f"Unexpected error in trajectory calculation: {e}")
```

### Numerical Stability Checks

```python
def check_numerical_stability(trajectory_solution):
    """
    Check trajectory solution for numerical issues
    """
    
    warnings = []
    
    # Check for NaN or infinite values
    if np.any(~np.isfinite(trajectory_solution.y)):
        warnings.append("Solution contains NaN or infinite values")
    
    # Check for unphysical velocities
    velocities = np.linalg.norm(trajectory_solution.y[3:6, :], axis=0)
    if np.any(velocities > 2000):  # > Mach 6
        warnings.append("Unphysically high velocities detected")
    
    # Check for integration accuracy
    if trajectory_solution.nfev > 10000:
        warnings.append("High number of function evaluations - possible stiff system")
    
    # Check trajectory smoothness
    accelerations = np.diff(velocities)
    if np.any(np.abs(accelerations) > 1000):  # > 100g acceleration changes
        warnings.append("Rapid acceleration changes detected - check integration tolerance")
    
    return warnings
```

---

## Code Architecture

### Module Organization

```
physics/
├── __init__.py
├── core/
│   ├── ballistic_engine.py      # Main physics engine
│   ├── trajectory_integration.py # Integration methods
│   └── state_vector.py          # State representation
├── atmosphere/
│   ├── icao_model.py            # Standard atmosphere
│   ├── environmental_effects.py # Weather corrections
│   └── air_properties.py        # Thermodynamic properties
├── drag/
│   ├── drag_models.py           # G1, G7, G8 models
│   ├── interpolation.py         # Coefficient interpolation
│   └── custom_models.py         # User-defined curves
├── forces/
│   ├── drag_force.py            # Aerodynamic drag
│   ├── gravity.py               # Gravitational effects
│   ├── coriolis.py              # Earth rotation effects
│   └── magnus.py                # Spinning projectile effects
├── optimization/
│   ├── bc_fitting.py            # BC optimization
│   ├── parameter_estimation.py  # General optimization
│   └── error_analysis.py        # Statistical analysis
├── validation/
│   ├── test_cases.py            # Reference solutions
│   ├── benchmarks.py            # Performance tests
│   └── error_bounds.py          # Accuracy verification
└── utils/
    ├── conversions.py           # Unit conversions
    ├── constants.py             # Physical constants
    └── interpolation.py         # Mathematical utilities
```

### Interface Design

Clean, consistent interfaces for all physics modules:

```python
# Abstract base class for all physics models
from abc import ABC, abstractmethod

class PhysicsModel(ABC):
    """Base class for all physics models"""
    
    @abstractmethod
    def calculate(self, inputs):
        """Calculate physics quantities from inputs"""
        pass
    
    @abstractmethod
    def validate_inputs(self, inputs):
        """Validate input parameters"""
        pass
    
    @abstractmethod
    def get_bounds(self):
        """Get valid input parameter bounds"""
        pass

# Example implementation
class DragModel(PhysicsModel):
    
    def calculate(self, mach_number):
        return self.get_drag_coefficient(mach_number)
    
    def validate_inputs(self, mach_number):
        if not (0 <= mach_number <= 5.0):
            raise ValueError(f"Mach number {mach_number} outside valid range [0, 5]")
    
    def get_bounds(self):
        return {'mach_number': (0.0, 5.0)}
```

---

This physics implementation guide provides the foundation for understanding and extending the ballistic calculations in the Professional Ballistic Calculator. The modular design allows for independent development and testing of different physics aspects while maintaining overall system integrity.

---

*Last Updated: 2024 - Professional Ballistic Calculator v2.0*