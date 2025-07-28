# Project Architecture

Comprehensive overview of the Professional Ballistic Calculator architecture, showing the transition from monolithic design to modular structure and the planned evolution to 6DOF research-grade capabilities.

## Current Architecture Overview

### **System Design Philosophy**

The Professional Ballistic Calculator follows these core architectural principles:

1. **Physics-First Approach** - All calculations prioritize physical accuracy over computational speed
2. **Professional-Grade Validation** - Every calculation validated against published reference solutions
3. **Modular Evolution** - Systematic refactoring from monolithic to component-based architecture
4. **SI Units Throughout** - Unit conversions only at UI boundaries to prevent calculation errors
5. **Thread-Safe Design** - Long calculations in background threads with progress tracking

---

## Monolithic Structure (Current State)

### **Single File Architecture**
**File:** `bc_enhanced.py` (4,926 lines)

```
bc_enhanced.py
├── Data Models (Lines 31-118)
│   ├── CustomDragModel
│   ├── MultiRangeData  
│   ├── EnvironmentalConditions
│   ├── Bullet
│   └── ShotData
│
├── Utility Functions (Lines 73-88)
│   ├── fahrenheit_to_celsius()
│   ├── celsius_to_fahrenheit()
│   └── inhg_to_hpa()
│
├── BulletDatabase (Lines 118-741)
│   ├── 700+ factory ammunition entries
│   ├── Manufacturer-specific methods
│   └── Caliber/name lookup functions
│
├── ValidationSuite (Lines 741-1063)
│   ├── Reference test cases
│   ├── Physics consistency checks
│   └── Error tolerance validation
│
├── BallisticEngine (Lines 1110-2257)
│   ├── 6DOF trajectory equations
│   ├── Atmospheric physics (ICAO)
│   ├── Drag coefficient interpolation
│   ├── BC optimization algorithms
│   └── Environmental effects
│
├── POIPredictor (Lines 2258-2334)
│   └── Point of impact prediction
│
├── KalmanBCFilter (Lines 2335-2400)
│   └── BC estimation refinement
│
└── BallisticSimulatorGUI (Lines 2401-4926)
    ├── CustomTkinter interface
    ├── Multi-view architecture
    ├── Background threading
    └── Real-time calculations
```

### **Component Dependencies (Current)**

```
┌─────────────────────────────────────────────┐
│                                             │
│  BallisticSimulatorGUI (2525 lines)        │
│  ┌─────────────────────────────────────┐    │
│  │  BallisticEngine (1147 lines)      │    │
│  │  ┌───────────────────────────────┐  │    │
│  │  │  BulletDatabase (623 lines)  │  │    │
│  │  │  ┌─────────────────────────┐  │  │    │
│  │  │  │  Data Models (87 lines) │  │  │    │
│  │  │  │  Utils (15 lines)       │  │  │    │
│  │  │  └─────────────────────────┘  │  │    │
│  │  └───────────────────────────────┘  │    │
│  └─────────────────────────────────────┘    │
│                                             │
└─────────────────────────────────────────────┘
```

**Issues with Monolithic Design:**
- **Tight Coupling** - Changes to data models affect GUI code
- **Testing Complexity** - Cannot test physics without GUI dependencies  
- **Maintenance Burden** - Single file with nearly 5000 lines
- **Collaboration Friction** - Multiple developers editing same file
- **Reusability Limited** - Cannot use physics engine independently

---

## Target Modular Architecture

### **Package Structure (Post-Refactoring)**

```
professional-ballistic-calculator/
├── core/                          # ✅ COMPLETE (Phase 1)
│   ├── __init__.py               # Package exports
│   ├── models.py                 # Data classes
│   ├── constants.py              # Physical constants & bounds
│   └── utils.py                  # Unit conversions & utilities
│
├── physics/                       # 🔄 IN PROGRESS (Phase 2)
│   ├── __init__.py               # Physics engine exports
│   ├── engine.py                 # Main BallisticEngine class
│   ├── atmosphere.py             # ICAO atmospheric modeling
│   ├── drag_models.py            # G1/G7/custom drag coefficients
│   ├── trajectory.py             # 6DOF trajectory integration
│   ├── environmental.py          # Coriolis, Magnus, wind effects
│   └── optimization.py           # BC fitting algorithms
│
├── data/                          # 📋 PLANNED (Phase 2)
│   ├── __init__.py               # Data management exports
│   ├── bullet_database.py        # 700+ bullet specifications
│   ├── manufacturers/            # Manufacturer-specific data
│   │   ├── hornady.py
│   │   ├── berger.py
│   │   ├── sierra.py
│   │   └── ...
│   └── validation_data.py        # Reference solutions
│
├── business/                      # 📋 PLANNED (Phase 3)
│   ├── __init__.py               # Business logic exports
│   ├── workflows.py              # Common calculation workflows
│   ├── prediction.py             # POI prediction (POIPredictor)
│   ├── filtering.py              # Kalman BC filter
│   └── analysis.py               # Multi-range analysis
│
├── gui/                           # 🚀 FUTURE (Phase 4)
│   ├── __init__.py               # GUI exports
│   ├── main_window.py            # Main application window
│   ├── views/                    # Individual view components
│   │   ├── ballistics_view.py
│   │   ├── analysis_view.py
│   │   ├── validation_view.py
│   │   └── history_view.py
│   ├── widgets/                  # Custom widget components
│   └── threading.py              # Background calculation threading
│
├── tests/                         # 📋 PLANNED (Phase 2)
│   ├── __init__.py
│   ├── test_core.py              # ✅ Existing
│   ├── test_physics.py           # Unit tests for physics
│   ├── test_data.py              # Database validation tests
│   ├── validation/               # Reference solution tests
│   │   ├── test_6_5_creedmoor.py
│   │   ├── test_308_win.py
│   │   └── test_300_wm.py
│   └── integration/              # Full system tests
│
├── docs/                          # 📋 PLANNED
│   ├── api/                      # API documentation
│   ├── physics/                  # Mathematical reference
│   └── user_guide/               # User documentation
│
├── bc_enhanced.py                 # Main application entry point
├── physics.md                     # Mathematical reference
├── requirements.txt               # Dependencies
└── README.md                      # Project documentation
```

### **Component Interaction (Target)**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│                 │    │                 │    │                 │
│   GUI Package   │────│ Business Logic  │────│ Physics Engine  │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐    ┌─────────────────┐
                    │                 │    │                 │
                    │  Data Package   │    │  Core Package   │
                    │                 │    │                 │
                    └─────────────────┘    └─────────────────┘
```

**Benefits of Modular Design:**
- **Separation of Concerns** - Physics, data, and GUI are independent
- **Independent Testing** - Each component tested in isolation
- **Parallel Development** - Multiple developers can work simultaneously
- **Reusability** - Physics engine usable in other applications
- **Maintainability** - Changes isolated to specific modules

---

## Data Flow Architecture

### **Current Data Flow (Monolithic)**

```
User Input → GUI Methods → Direct BallisticEngine calls → Database queries → Results
     ↑                                                                        ↓
     └────────────────── Direct GUI updates ←──────────────────────────────────┘
```

### **Target Data Flow (Modular)**

```
┌─────────────┐    ┌──────────────────┐    ┌─────────────────┐
│             │    │                  │    │                 │
│ GUI Layer   │ ──→│ Business Layer   │ ──→│ Physics Engine  │
│             │    │                  │    │                 │
└─────────────┘    └──────────────────┘    └─────────────────┘
      ↑                      ↑                       ↑
      │                      │                       │
      │            ┌─────────────────┐               │
      │            │                 │               │
      └────────────│  Data Package   │───────────────┘
                   │                 │
                   └─────────────────┘
                            ↑
                   ┌─────────────────┐
                   │                 │
                   │  Core Package   │
                   │                 │
                   └─────────────────┘
```

---

## Physics Engine Architecture

### **Current BallisticEngine Structure**

```python
class BallisticEngine:
    # Atmospheric calculations (300 lines)
    def air_density()
    def icao_temperature()
    def icao_pressure()
    def speed_of_sound()
    
    # Drag modeling (200 lines)
    def get_drag_coefficient()
    def interpolate_g1_table()
    def interpolate_g7_table()
    
    # Trajectory integration (400 lines)
    def trajectory_ode()
    def simulate_trajectory()
    def calculate_tof()
    
    # BC optimization (300 lines)
    def calculate_bc_from_tof()
    def optimize_bc()
    def validate_bc_bounds()
    
    # Environmental effects (200 lines)
    def apply_coriolis()
    def apply_magnus()
    def apply_wind()
```

### **Target Physics Package Structure**

```python
# physics/engine.py - Main coordination
class BallisticEngine:
    def __init__(self, atmosphere, drag_model, trajectory_solver):
        self.atmosphere = atmosphere
        self.drag_model = drag_model  
        self.trajectory_solver = trajectory_solver
    
    def calculate_bc_from_tof(self, ...):
        # Orchestrates other components
        
# physics/atmosphere.py - Atmospheric modeling
class AtmosphereModel:
    def air_density(self, temp, pressure, humidity, altitude)
    def icao_standard(self, altitude)
    def speed_of_sound(self, temperature)

# physics/drag_models.py - Drag coefficient handling
class DragModel:
    def get_coefficient(self, mach, drag_type)
    def interpolate_table(self, mach, table_data)

# physics/trajectory.py - Integration methods  
class TrajectorySolver:
    def solve_ode(self, initial_conditions, forces_func)
    def integrate_6dof(self, state_vector, dt)

# physics/environmental.py - Environmental effects
class EnvironmentalEffects:
    def coriolis_acceleration(self, velocity, latitude, azimuth)
    def magnus_force(self, velocity, spin_rate, air_density)
    def wind_effects(self, velocity, wind_vector)
```

---

## GUI Architecture

### **Current GUI Structure (CustomTkinter)**

```python
class BallisticSimulatorGUI:
    def __init__(self):
        # 400 lines of GUI setup
        
    def create_sidebar(self):          # 100 lines
    def create_ballistics_view(self):  # 300 lines  
    def create_analysis_view(self):    # 200 lines
    def create_validation_view(self):  # 250 lines
    def create_custom_models_view(self): # 200 lines
    def create_history_view(self):     # 150 lines
    
    def switch_view(self):             # 50 lines
    def run_calculations(self):        # 300 lines
    def update_displays(self):         # 200 lines
    
    # Background threading
    def _calculate_bc_thread(self):    # 100 lines
    def _show_progress_window(self):   # 100 lines
```

### **Target GUI Package Structure**

```python
# gui/main_window.py
class MainWindow:
    def __init__(self):
        self.view_manager = ViewManager()
        self.calculation_manager = CalculationManager()
        
# gui/views/ballistics_view.py
class BallisticsView:
    def create_widgets(self)
    def handle_input(self)
    def update_display(self)

# gui/widgets/
class BulletSelector(ctk.CTkFrame):
class EnvironmentPanel(ctk.CTkFrame):
class ResultsDisplay(ctk.CTkFrame):

# gui/threading.py
class CalculationManager:
    def run_background_calculation(self, calc_func, callback)
    def show_progress(self, title, message)
```

---

## Database Architecture

### **Current Database Structure**

```python
class BulletDatabase:
    def __init__(self):
        self.bullets = []  # Single list with 700+ bullets
        self._load_bullets()  # Loads all data in __init__
        
    def _add_hornady_bullets(self):    # 150 lines
    def _add_berger_bullets(self):     # 100 lines  
    def _add_sierra_bullets(self):     # 120 lines
    def _add_nosler_bullets(self):     # 80 lines
    # ... more manufacturers
    
    def get_bullets_by_caliber(self, caliber):
    def get_bullet_by_name(self, name):
    def search_bullets(self, criteria):
```

### **Target Data Package Structure**

```python
# data/bullet_database.py
class BulletDatabase:
    def __init__(self):
        self.manufacturers = {}
        self._load_manufacturers()
        
    def get_bullets_by_caliber(self, caliber):
    def search(self, criteria):

# data/manufacturers/hornady.py
class HornadyBullets:
    @staticmethod
    def get_bullet_data():
        return [
            Bullet(...),
            Bullet(...),
        ]

# data/manufacturers/berger.py  
class BergerBullets:
    @staticmethod
    def get_bullet_data():
        # Berger-specific bullets
```

---

## Testing Architecture

### **Current Testing (Limited)**

```python
# test_core_modules.py (132 lines)
def test_data_models():
def test_unit_conversions():  
def test_constants_and_bounds():
def test_physics_calculations():
```

### **Target Testing Structure**

```python
# tests/test_physics.py
class TestBallisticEngine:
    def test_atmospheric_calculations(self)
    def test_drag_coefficient_interpolation(self)
    def test_trajectory_integration(self)
    def test_bc_optimization(self)

# tests/validation/test_reference_solutions.py
class TestReferenceSolutions:
    def test_6_5_creedmoor_1000yd(self)
    def test_308_win_800yd(self)
    def test_300_wm_1500yd(self)

# tests/integration/test_full_system.py
class TestFullSystem:
    def test_end_to_end_calculation(self)
    def test_gui_integration(self)
    def test_performance_benchmarks(self)
```

---

## Performance Architecture

### **Current Performance Characteristics**

- **Single Trajectory:** ~0.05 seconds (4DOF)
- **BC Optimization:** ~1.5 seconds
- **GUI Responsiveness:** Real-time with background threading
- **Memory Usage:** ~50MB (including GUI)
- **Database Queries:** In-memory linear search

### **Target Performance Goals**

| Operation | Current | 6DOF Target | Optimization Strategy |
|-----------|---------|-------------|----------------------|
| Single Trajectory | 0.05s | 0.5s | JIT compilation, vectorization |
| BC Optimization | 1.5s | 8.0s | Parallel evaluation, better bounds |
| Monte Carlo (100) | 5s | 50s | Parallel processing, optimized integration |
| Database Query | 0.001s | 0.001s | Indexed search, lazy loading |
| GUI Updates | Real-time | Real-time | Maintain background threading |

### **Performance Optimization Strategy**

```python
# JIT Compilation for Hot Paths
from numba import jit, njit

@njit
def trajectory_ode_6dof_compiled(t, y, bullet_params, env_params):
    # Compiled physics calculations
    # 10-100× speedup for trajectory integration
    
# Parallel Processing
from joblib import Parallel, delayed

def monte_carlo_parallel(n_samples=1000):
    results = Parallel(n_jobs=-1)(
        delayed(single_trajectory)(sample)
        for sample in range(n_samples)
    )
    return results

# Memory Optimization
class LazyBulletDatabase:
    def __getitem__(self, key):
        # Load manufacturer data only when accessed
        return self._load_manufacturer(key)
```

---

## Security and Reliability Architecture

### **Error Handling Strategy**

```python
# Physics Bounds Checking
def validate_inputs(velocity, range_m, tof):
    if not (100 <= velocity <= 1500):
        raise ValueError(f"Velocity {velocity} outside physical bounds")
    if not (1 <= range_m <= 3000):  
        raise ValueError(f"Range {range_m} outside supported bounds")
    if not validate_tof_measurement(velocity, range_m, tof):
        raise ValueError("TOF measurement not physically reasonable")

# Numerical Stability
def ensure_quaternion_normalized(q):
    norm = np.linalg.norm(q)
    if abs(norm - 1.0) > 1e-6:
        return q / norm
    return q

# Graceful Degradation
def calculate_bc_with_fallback(mv, range_m, tof, bullet, env):
    try:
        return enhanced_bc_calculation(mv, range_m, tof, bullet, env)
    except OptimizationError:
        return simple_bc_calculation(mv, range_m, tof, bullet, env)
```

### **Threading Safety**

```python
# Thread-Safe Calculations
import threading
from concurrent.futures import ThreadPoolExecutor

class ThreadSafeCalculationManager:
    def __init__(self):
        self.executor = ThreadPoolExecutor(max_workers=4)
        self.active_calculations = {}
        self.lock = threading.Lock()
        
    def submit_calculation(self, calc_func, *args, **kwargs):
        with self.lock:
            future = self.executor.submit(calc_func, *args, **kwargs)
            calc_id = id(future)
            self.active_calculations[calc_id] = future
            return calc_id
```

---

## Configuration and Deployment Architecture

### **Configuration Management**

```python
# config/settings.py
@dataclass
class CalculationSettings:
    integration_tolerance: float = 1e-8
    max_integration_steps: int = 10000
    optimization_tolerance: float = 1e-6
    default_atmosphere: str = "ICAO"
    
@dataclass  
class PerformanceSettings:
    use_jit_compilation: bool = True
    parallel_monte_carlo: bool = True
    max_worker_threads: int = 4
    cache_bullet_data: bool = True

@dataclass
class UISettings:
    theme: str = "dark"
    auto_calculate: bool = True
    show_progress_windows: bool = True
    decimal_precision: int = 3
```

### **Package Distribution**

```python
# setup.py
setup(
    name="professional-ballistic-calculator",
    version="2.0.0",
    packages=find_packages(),
    install_requires=[
        "customtkinter>=5.0.0",
        "numpy>=1.21.0", 
        "scipy>=1.7.0",
        "matplotlib>=3.4.0",
        "pandas>=1.3.0",
        "numba>=0.56.0",      # For 6DOF performance
        "quaternion>=2022.4.2", # For 6DOF rotation
        "joblib>=1.1.0",      # For parallel processing
    ],
    extras_require={
        "research": ["openfoam-python>=1.0", "vtk>=9.0"],
        "dev": ["pytest>=6.0", "black>=21.0", "mypy>=0.910"],
    },
    entry_points={
        "console_scripts": [
            "ballistic-calculator=bc_enhanced:main",
        ],
    },
)
```

---

## Evolution Timeline

### **Phase 1: Foundation** ✅ **COMPLETE**
- Extracted core data models and utilities
- Established modular architecture foundation
- Created comprehensive testing framework

### **Phase 2: Component Separation** 🔄 **IN PROGRESS**  
- Extract physics engine to dedicated package
- Separate data management from monolithic structure
- Update all imports to use modular components

### **Phase 3: Enhanced Physics** 📋 **PLANNED**
- Implement missing 4DOF physics (spin dynamics, enhanced Magnus)
- Add advanced atmospheric modeling
- Expand validation suite with commercial software comparisons

### **Phase 4: True 6DOF** 🚀 **FUTURE**
- Full rotational dynamics with quaternion attitude
- Angle of attack dependent aerodynamics  
- Performance optimization for real-time use

### **Phase 5: Research Features** 🔬 **RESEARCH**
- CFD integration framework
- Monte Carlo uncertainty quantification
- Publication-quality validation and documentation

---

## Summary

This architecture evolution transforms a well-engineered monolithic application into a world-class modular system while preserving the physics-first philosophy and professional-grade validation that makes the current system exceptional.

**Key Architectural Benefits:**
1. **Maintainability** - Clear separation of concerns
2. **Testability** - Independent component testing
3. **Extensibility** - Easy addition of new physics models
4. **Performance** - Optimized hot paths with JIT compilation
5. **Reliability** - Comprehensive error handling and validation
6. **Reusability** - Physics engine usable in other applications

The end result is a ballistic calculator that serves as both a professional tool for practitioners and a research platform for advancing the state of computational ballistics.

---

*This architecture document will be updated as the modular refactoring progresses and new requirements emerge.*
