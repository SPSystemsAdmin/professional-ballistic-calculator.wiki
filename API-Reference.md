# API Reference

Comprehensive API documentation for the Professional Ballistic Calculator, covering all modules, classes, and functions for both current monolithic structure and planned modular architecture.

## Table of Contents

1. [Core Package](#core-package)
2. [Physics Package](#physics-package) 
3. [Data Package](#data-package)
4. [Business Logic Package](#business-logic-package)
5. [GUI Package](#gui-package)
6. [Current Monolithic API](#current-monolithic-api)
7. [Examples and Usage](#examples-and-usage)

---

## Core Package

### `core.models`

Data classes representing fundamental ballistic entities.

#### `Bullet`

```python
@dataclass
class Bullet:
    """Represents a projectile with ballistic properties."""
    
    name: str                    # Manufacturer designation
    manufacturer: str           # Bullet manufacturer 
    weight_grains: float        # Projectile weight in grains
    diameter_inches: float      # Bullet diameter in inches
    ballistic_coefficient: float # BC value from manufacturer
    drag_model: str            # "G1", "G7", or "CUSTOM"
    ballistic_type: str        # "match", "hunting", "tactical", etc.
    
    # Optional properties
    sectional_density: Optional[float] = None
    form_factor: Optional[float] = None
    
    def __post_init__(self):
        """Calculate derived properties."""
        self.sectional_density = calculate_sectional_density(
            self.weight_grains, self.diameter_inches
        )
```

**Methods:**
- `to_dict() -> dict`: Convert to dictionary representation
- `from_dict(data: dict) -> Bullet`: Create from dictionary
- `validate() -> bool`: Check if bullet parameters are physically reasonable

#### `EnvironmentalConditions`

```python
@dataclass  
class EnvironmentalConditions:
    """Atmospheric and environmental parameters."""
    
    temperature_celsius: float = 15.0    # Air temperature (°C)
    pressure_hpa: float = 1013.25       # Barometric pressure (hPa)
    humidity_percent: float = 0.0       # Relative humidity (%)
    altitude_meters: float = 0.0        # Elevation above sea level (m)
    
    # Wind conditions
    wind_speed_ms: float = 0.0          # Wind speed (m/s)
    wind_direction_degrees: float = 0.0  # Wind direction (degrees from north)
    
    # Location for Coriolis calculations
    latitude_degrees: float = 45.0      # Shooting location latitude
    azimuth_degrees: float = 0.0        # Shooting azimuth (degrees from north)
```

**Methods:**
- `air_density() -> float`: Calculate air density (kg/m³)
- `speed_of_sound() -> float`: Calculate speed of sound (m/s)
- `to_standard_conditions() -> EnvironmentalConditions`: Convert to ICAO standard

#### `CustomDragModel`

```python
@dataclass
class CustomDragModel:
    """User-defined drag coefficient vs Mach number table."""
    
    name: str                           # Model identifier
    mach_numbers: List[float]          # Mach number array
    drag_coefficients: List[float]     # Corresponding drag coefficients
    reference_diameter: float          # Reference diameter (inches)
    
    def __post_init__(self):
        """Validate drag model data."""
        if len(self.mach_numbers) != len(self.drag_coefficients):
            raise ValueError("Mach numbers and drag coefficients must have same length")
        if not all(m1 < m2 for m1, m2 in zip(self.mach_numbers, self.mach_numbers[1:])):
            raise ValueError("Mach numbers must be monotonically increasing")
```

**Methods:**
- `interpolate(mach: float) -> float`: Get drag coefficient at given Mach number
- `extrapolate(mach: float) -> float`: Extrapolate beyond defined range
- `validate() -> bool`: Check model consistency

#### `MultiRangeData`

```python
@dataclass
class MultiRangeData:
    """Multiple range/velocity/TOF measurements for BC optimization."""
    
    muzzle_velocity: float              # Initial velocity (m/s)
    measurements: List[RangeMeasurement] # Range/TOF pairs
    bullet: Bullet                      # Bullet being measured
    conditions: EnvironmentalConditions # Environmental conditions
    
@dataclass
class RangeMeasurement:
    """Single range/time-of-flight measurement."""
    range_meters: float                # Distance to target (m)
    time_of_flight: float             # Measured TOF (seconds)
    velocity: Optional[float] = None   # Velocity at this range (if known)
    uncertainty: Optional[float] = None # Measurement uncertainty (seconds)
```

**Methods:**
- `add_measurement(range_m: float, tof: float)`: Add range/TOF pair
- `validate_measurements() -> bool`: Check measurement consistency  
- `get_bc_estimate() -> float`: Initial BC estimate from measurements

### `core.constants`

Physical constants and configuration values.

```python
# Physical Constants
GRAVITY = 9.80665                    # Standard gravity (m/s²)
EARTH_RADIUS = 6371000.0            # Earth radius (m)
EARTH_ROTATION_RATE = 7.2921159e-5  # Earth rotation rate (rad/s)

# Standard Atmosphere (ICAO)
SEA_LEVEL_PRESSURE = 101325.0       # Pa
SEA_LEVEL_TEMPERATURE = 288.15      # K  
SEA_LEVEL_DENSITY = 1.225           # kg/m³
TEMPERATURE_LAPSE_RATE = 0.0065     # K/m

# Drag Model Tables
G1_DRAG_TABLE: List[Tuple[float, float]] = [
    (0.00, 0.2629), (0.05, 0.2558), (0.10, 0.2487), ...
]

G7_DRAG_TABLE: List[Tuple[float, float]] = [
    (0.00, 0.1198), (0.05, 0.1197), (0.10, 0.1196), ...
]

# Bounds for Physical Validation
VELOCITY_BOUNDS = (100.0, 1500.0)   # m/s
RANGE_BOUNDS = (1.0, 3000.0)        # m
BC_BOUNDS_BY_CALIBER = {
    ".223": (0.15, 0.45),
    "6.5mm": (0.4, 0.7),
    ".308": (0.4, 0.6),
    ".338": (0.6, 1.0),
}
```

### `core.utils`

Utility functions for unit conversions and common calculations.

```python
def fahrenheit_to_celsius(temp_f: float) -> float:
    """Convert Fahrenheit to Celsius."""
    return (temp_f - 32.0) * 5.0 / 9.0

def celsius_to_fahrenheit(temp_c: float) -> float:
    """Convert Celsius to Fahrenheit."""
    return temp_c * 9.0 / 5.0 + 32.0

def inhg_to_hpa(pressure_inhg: float) -> float:
    """Convert inches of mercury to hectopascals."""
    return pressure_inhg * 33.86389

def hpa_to_inhg(pressure_hpa: float) -> float:
    """Convert hectopascals to inches of mercury."""
    return pressure_hpa / 33.86389

def calculate_sectional_density(weight_grains: float, diameter_inches: float) -> float:
    """Calculate sectional density from bullet weight and diameter."""
    return weight_grains / (7000.0 * diameter_inches**2)

def validate_bc_for_caliber(bc: float, caliber: str) -> bool:
    """Check if BC is reasonable for given caliber."""
    if caliber in BC_BOUNDS_BY_CALIBER:
        min_bc, max_bc = BC_BOUNDS_BY_CALIBER[caliber]
        return min_bc <= bc <= max_bc
    return True  # Unknown caliber, accept any reasonable BC
```

---

## Physics Package

### `physics.engine`

Main physics engine coordination.

#### `BallisticEngine`

```python
class BallisticEngine:
    """Main ballistic calculation engine."""
    
    def __init__(self, atmosphere_model=None, drag_model=None, solver=None):
        self.atmosphere = atmosphere_model or ICAtmosphereModel()
        self.drag_model = drag_model or StandardDragModel()
        self.solver = solver or RungeKuttaSolver()
        
    def calculate_trajectory(
        self, 
        bullet: Bullet,
        muzzle_velocity: float,
        angle_degrees: float,
        conditions: EnvironmentalConditions,
        max_range: float = 2000.0
    ) -> TrajectoryResult:
        """Calculate complete trajectory."""
        
    def calculate_bc_from_tof(
        self,
        muzzle_velocity: float,
        range_meters: float, 
        time_of_flight: float,
        bullet: Bullet,
        conditions: EnvironmentalConditions
    ) -> BCResult:
        """Calculate ballistic coefficient from measured TOF."""
        
    def optimize_multi_range_bc(
        self,
        data: MultiRangeData
    ) -> MultiRangeBCResult:
        """Fit BC to multiple range measurements."""
```

### `physics.atmosphere`

Atmospheric modeling and air density calculations.

#### `ICAtmosphereModel`

```python
class ICAtmosphereModel:
    """ICAO standard atmosphere implementation."""
    
    def air_density(
        self, 
        temperature_c: float,
        pressure_hpa: float, 
        humidity_percent: float = 0.0,
        altitude_m: float = 0.0
    ) -> float:
        """Calculate air density including humidity effects."""
        
    def icao_temperature(self, altitude_m: float) -> float:
        """ICAO standard temperature at altitude."""
        
    def icao_pressure(self, altitude_m: float) -> float:
        """ICAO standard pressure at altitude."""
        
    def speed_of_sound(self, temperature_k: float) -> float:
        """Calculate speed of sound in air."""
        return 20.05 * np.sqrt(temperature_k)
```

### `physics.drag_models`

Drag coefficient handling for different projectile types.

#### `StandardDragModel`

```python
class StandardDragModel:
    """G1/G7 standard drag model implementation."""
    
    def get_drag_coefficient(
        self,
        mach_number: float,
        model_type: str = "G1"
    ) -> float:
        """Get drag coefficient for given Mach number."""
        
    def interpolate_table(
        self,
        mach: float,
        table_data: List[Tuple[float, float]]
    ) -> float:
        """Interpolate drag coefficient from table."""
        
class CustomDragModel:
    """User-defined drag model."""
    
    def __init__(self, drag_data: CustomDragModel):
        self.data = drag_data
        
    def get_drag_coefficient(self, mach_number: float) -> float:
        """Get drag coefficient from custom model."""
```

### `physics.trajectory`

Trajectory integration and differential equation solving.

#### `TrajectorySolver`

```python
class TrajectorySolver:
    """Base class for trajectory integration methods."""
    
    def solve_trajectory(
        self,
        initial_conditions: InitialConditions,
        forces_function: Callable,
        time_span: Tuple[float, float],
        max_step: float = 0.01
    ) -> TrajectoryResult:
        """Solve trajectory differential equation."""

class RungeKuttaSolver(TrajectorySolver):
    """Runge-Kutta integration implementation."""
    
    def __init__(self, tolerance: float = 1e-8):
        self.tolerance = tolerance
        
class SixDOFSolver(TrajectorySolver):
    """6 Degree-of-Freedom trajectory solver."""
    
    def solve_6dof(
        self,
        initial_state: State6DOF,
        forces_function: Callable,
        time_span: Tuple[float, float]
    ) -> Trajectory6DOF:
        """Solve full 6DOF trajectory with rotation."""
```

### `physics.environmental`

Environmental effects on projectile motion.

#### `EnvironmentalEffects`

```python
class EnvironmentalEffects:
    """Calculate environmental forces on projectile."""
    
    def coriolis_acceleration(
        self,
        velocity: np.ndarray,
        latitude_rad: float,
        azimuth_rad: float
    ) -> np.ndarray:
        """Calculate Coriolis acceleration vector."""
        
    def magnus_force(
        self,
        velocity: np.ndarray,
        angular_velocity: np.ndarray,
        air_density: float,
        reference_area: float
    ) -> np.ndarray:
        """Calculate Magnus force from projectile spin."""
        
    def wind_acceleration(
        self,
        projectile_velocity: np.ndarray,
        wind_velocity: np.ndarray,
        drag_coefficient: float,
        air_density: float,
        reference_area: float,
        projectile_mass: float
    ) -> np.ndarray:
        """Calculate wind effect on trajectory."""
```

---

## Data Package

### `data.bullet_database`

Bullet specification database management.

#### `BulletDatabase`

```python
class BulletDatabase:
    """Comprehensive bullet specification database."""
    
    def __init__(self):
        self.bullets: List[Bullet] = []
        self.manufacturers: Dict[str, List[Bullet]] = {}
        self._load_all_manufacturers()
        
    def get_bullets_by_caliber(self, caliber: str) -> List[Bullet]:
        """Get all bullets matching caliber designation."""
        
    def get_bullet_by_name(self, name: str) -> Optional[Bullet]:
        """Find bullet by exact name match."""
        
    def search_bullets(
        self,
        manufacturer: Optional[str] = None,
        caliber: Optional[str] = None,
        weight_range: Optional[Tuple[float, float]] = None,
        bc_range: Optional[Tuple[float, float]] = None,
        ballistic_type: Optional[str] = None
    ) -> List[Bullet]:
        """Advanced bullet search with multiple criteria."""
        
    def add_custom_bullet(self, bullet: Bullet) -> None:
        """Add user-defined bullet to database."""
        
    def get_manufacturers() -> List[str]:
        """Get list of all manufacturers in database."""
        
    def get_calibers() -> List[str]:
        """Get list of all available calibers."""

    @property
    def count(self) -> int:
        """Total number of bullets in database."""
        return len(self.bullets)
```

### `data.manufacturers`

Individual manufacturer bullet data.

```python
# data/manufacturers/hornady.py
class HornadyBullets:
    @staticmethod
    def get_bullets() -> List[Bullet]:
        """Return all Hornady bullet specifications."""
        return [
            Bullet(
                name="168 gr ELD Match",
                manufacturer="Hornady",
                weight_grains=168,
                diameter_inches=0.308,
                ballistic_coefficient=0.523,
                drag_model="G1",
                ballistic_type="match"
            ),
            # ... more bullets
        ]

# data/manufacturers/berger.py  
class BergerBullets:
    @staticmethod
    def get_bullets() -> List[Bullet]:
        """Return all Berger bullet specifications."""
        # Implementation with Berger bullet data
```

### `data.validation_data`

Reference solutions for algorithm validation.

```python
class ValidationSuite:
    """Reference ballistic solutions for algorithm validation."""
    
    @staticmethod
    def get_reference_solutions() -> List[ReferenceSolution]:
        """Get all validated reference solutions."""
        return [
            ReferenceSolution(
                name="6.5 Creedmoor 140gr @ 1000yd",
                bullet=Bullet(...),
                muzzle_velocity=850.0,
                range_meters=914.4,
                expected_tof=1.18,
                tolerance=0.01,
                conditions=EnvironmentalConditions()
            ),
            # ... more reference solutions
        ]
        
    def validate_calculation(
        self,
        engine: BallisticEngine,
        solution: ReferenceSolution
    ) -> ValidationResult:
        """Validate calculation against reference solution."""
```

---

## Business Logic Package

### `business.workflows`

High-level calculation workflows.

#### `BallisticWorkflow`

```python
class BallisticWorkflow:
    """High-level ballistic calculation workflows."""
    
    def __init__(self, engine: BallisticEngine, database: BulletDatabase):
        self.engine = engine
        self.database = database
        
    def calculate_drop_table(
        self,
        bullet: Bullet,
        muzzle_velocity: float,
        conditions: EnvironmentalConditions,
        ranges: List[float]
    ) -> DropTable:
        """Generate complete drop table for given ranges."""
        
    def optimize_load_development(
        self,
        bullet: Bullet,
        velocity_range: Tuple[float, float],
        target_range: float,
        target_conditions: EnvironmentalConditions
    ) -> LoadOptimizationResult:
        """Optimize powder charge for target performance."""
        
    def compare_bullets(
        self,
        bullets: List[Bullet],
        muzzle_velocity: float,
        conditions: EnvironmentalConditions,
        comparison_ranges: List[float]
    ) -> BulletComparisonResult:
        """Compare multiple bullets at same velocity."""
```

### `business.prediction`

Point of impact prediction.

#### `POIPredictor`

```python
class POIPredictor:
    """Point of impact prediction from BC measurements."""
    
    def __init__(self, engine: BallisticEngine):
        self.engine = engine
        self.measurement_history: List[ShotData] = []
        
    def add_shot_data(self, shot: ShotData) -> None:
        """Add measured shot data to prediction model."""
        
    def predict_poi(
        self,
        bullet: Bullet,
        muzzle_velocity: float,
        target_range: float,
        conditions: EnvironmentalConditions
    ) -> POIPrediction:
        """Predict point of impact at target range."""
        
    def estimate_bc_from_shots(self) -> BCEstimate:
        """Estimate BC from accumulated shot data."""
```

### `business.filtering`

Advanced BC estimation with Kalman filtering.

#### `KalmanBCFilter`

```python
class KalmanBCFilter:
    """Kalman filter for refined BC estimation."""
    
    def __init__(
        self,
        initial_bc: float,
        initial_uncertainty: float = 0.05,
        process_noise: float = 0.001,
        measurement_noise: float = 0.01
    ):
        self.state = initial_bc
        self.uncertainty = initial_uncertainty
        self.process_noise = process_noise
        self.measurement_noise = measurement_noise
        
    def update(
        self,
        measured_tof: float,
        predicted_tof: float,
        measurement_uncertainty: float
    ) -> None:
        """Update BC estimate with new measurement."""
        
    def get_bc_estimate(self) -> Tuple[float, float]:
        """Get current BC estimate and uncertainty."""
        return self.state, self.uncertainty
```

---

## GUI Package

### `gui.main_window`

Main application window coordination.

#### `MainWindow`

```python
class MainWindow:
    """Main application window controller."""
    
    def __init__(self):
        self.root = ctk.CTk()
        self.view_manager = ViewManager(self.root)
        self.calculation_manager = CalculationManager()
        self.engine = BallisticEngine()
        self.database = BulletDatabase()
        
    def run(self) -> None:
        """Start the application main loop."""
        self.root.mainloop()
        
    def setup_views(self) -> None:
        """Initialize all view components."""
        
    def handle_calculation_request(self, calc_type: str, params: dict) -> None:
        """Handle calculation requests from views."""
```

### `gui.views`

Individual view components.

```python
# gui/views/ballistics_view.py
class BallisticsView(ctk.CTkFrame):
    """Main ballistic calculation view."""
    
    def __init__(self, parent, calculation_callback):
        super().__init__(parent)
        self.calculation_callback = calculation_callback
        self.setup_widgets()
        
    def setup_widgets(self) -> None:
        """Create and layout view widgets."""
        
    def on_calculate(self) -> None:
        """Handle calculate button press."""
        
    def update_results(self, results: CalculationResult) -> None:
        """Update display with calculation results."""

# gui/views/analysis_view.py  
class AnalysisView(ctk.CTkFrame):
    """Multi-range BC analysis view."""
    
# gui/views/validation_view.py
class ValidationView(ctk.CTkFrame):
    """Algorithm validation view."""
```

### `gui.widgets`

Custom widget components.

```python
# gui/widgets/bullet_selector.py
class BulletSelector(ctk.CTkFrame):
    """Bullet selection widget with search."""
    
    def __init__(self, parent, database: BulletDatabase, callback):
        self.database = database
        self.selection_callback = callback
        self.setup_widgets()
        
    def on_search(self, query: str) -> None:
        """Handle bullet search."""
        
    def on_selection_changed(self, bullet: Bullet) -> None:
        """Handle bullet selection change."""

# gui/widgets/environment_panel.py
class EnvironmentPanel(ctk.CTkFrame):
    """Environmental conditions input panel."""
    
    def get_conditions(self) -> EnvironmentalConditions:
        """Get current environmental settings."""
        
    def set_conditions(self, conditions: EnvironmentalConditions) -> None:
        """Set environmental values."""
```

### `gui.threading`

Background calculation management.

```python
class CalculationManager:
    """Manages background calculations with progress tracking."""
    
    def __init__(self):
        self.executor = ThreadPoolExecutor(max_workers=4)
        self.active_calculations: Dict[str, Future] = {}
        
    def submit_calculation(
        self,
        calc_func: Callable,
        callback: Callable,
        progress_title: str,
        *args,
        **kwargs
    ) -> str:
        """Submit calculation to background thread."""
        
    def show_progress_window(
        self,
        title: str,
        message: str,
        parent: Optional[ctk.CTk] = None
    ) -> ProgressWindow:
        """Show progress dialog for long calculations."""
```

---

## Current Monolithic API

### Main Application Class

```python
class BallisticSimulatorGUI:
    """Current monolithic application (bc_enhanced.py)."""
    
    def __init__(self):
        """Initialize complete application."""
        self.setup_window()
        self.create_variables()
        self.create_sidebar()
        self.setup_views()
        self.engine = BallisticEngine()
        self.database = BulletDatabase()
        self.validation_suite = ValidationSuite()
        
    # Core calculation methods
    def calculate_bc_from_inputs(self) -> None:
        """Main BC calculation from GUI inputs."""
        
    def run_multi_range_analysis(self) -> None:
        """Multi-range BC optimization."""
        
    def run_validation_suite(self) -> None:
        """Run all validation tests."""
        
    # View management
    def switch_view(self, view_name: str) -> None:
        """Switch between application views."""
        
    def create_ballistics_view(self) -> None:
        """Create main ballistics calculation view."""
        
    def create_analysis_view(self) -> None:
        """Create multi-range analysis view."""
        
    def create_validation_view(self) -> None:
        """Create validation test view."""
        
    # Background threading
    def _calculate_bc_thread(self, *args) -> None:
        """Background BC calculation thread."""
        
    def _show_progress_window(self, title: str, message: str) -> None:
        """Show calculation progress dialog."""
        
    # Utility methods
    def update_tof_automatically(self) -> None:
        """Auto-update TOF when parameters change."""
        
    def populate_bullet_selector(self) -> None:
        """Populate bullet selection dropdown."""
```

---

## Examples and Usage

### Basic BC Calculation

```python
from core.models import Bullet, EnvironmentalConditions
from physics.engine import BallisticEngine

# Create bullet
bullet = Bullet(
    name="168 gr ELD Match",
    manufacturer="Hornady", 
    weight_grains=168,
    diameter_inches=0.308,
    ballistic_coefficient=0.523,
    drag_model="G1",
    ballistic_type="match"
)

# Environmental conditions  
conditions = EnvironmentalConditions(
    temperature_celsius=15.0,
    pressure_hpa=1013.25,
    humidity_percent=50.0
)

# Calculate BC from measured data
engine = BallisticEngine()
result = engine.calculate_bc_from_tof(
    muzzle_velocity=850.0,    # m/s
    range_meters=914.4,       # 1000 yards
    time_of_flight=1.18,      # seconds
    bullet=bullet,
    conditions=conditions
)

print(f"Calculated BC: {result.ballistic_coefficient:.3f}")
print(f"Form Factor: {result.form_factor:.3f}")
```

### Multi-Range Analysis

```python
from core.models import MultiRangeData, RangeMeasurement

# Create multi-range data
data = MultiRangeData(
    muzzle_velocity=850.0,
    bullet=bullet,
    conditions=conditions,
    measurements=[
        RangeMeasurement(range_meters=500.0, time_of_flight=0.58),
        RangeMeasurement(range_meters=914.4, time_of_flight=1.18), 
        RangeMeasurement(range_meters=1200.0, time_of_flight=1.65)
    ]
)

# Optimize BC across all ranges
result = engine.optimize_multi_range_bc(data)
print(f"Optimized BC: {result.best_bc:.3f}")
print(f"RMS Error: {result.rms_error:.4f} seconds")
```

### Custom Drag Model

```python
from core.models import CustomDragModel
from physics.drag_models import CustomDragModel as DragModelEngine

# Define custom drag curve
custom_model = CustomDragModel(
    name="Custom 6.5mm",
    mach_numbers=[0.0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0],
    drag_coefficients=[0.52, 0.51, 0.48, 0.55, 0.62, 0.68, 0.72],
    reference_diameter=0.264
)

# Use in calculation
drag_engine = DragModelEngine(custom_model)
bc_result = engine.calculate_bc_from_tof(
    muzzle_velocity=850.0,
    range_meters=914.4, 
    time_of_flight=1.18,
    bullet=bullet,
    conditions=conditions,
    drag_model=drag_engine
)
```

### Trajectory Calculation

```python
from physics.trajectory import RungeKuttaSolver

# Calculate complete trajectory
trajectory = engine.calculate_trajectory(
    bullet=bullet,
    muzzle_velocity=850.0,
    angle_degrees=0.0,       # Flat fire
    conditions=conditions,
    max_range=1500.0
)

# Access trajectory data
for point in trajectory.points:
    print(f"Range: {point.range:.1f}m, "
          f"Drop: {point.drop:.3f}m, "
          f"TOF: {point.time:.3f}s")
```

### Database Usage

```python
from data.bullet_database import BulletDatabase

# Initialize database
db = BulletDatabase()

# Search for bullets
creedmoor_bullets = db.get_bullets_by_caliber("6.5mm")
match_bullets = db.search_bullets(ballistic_type="match", bc_range=(0.5, 0.7))

# Find specific bullet
eld_match = db.get_bullet_by_name("140 gr ELD Match")
if eld_match:
    print(f"Found: {eld_match.name} - BC: {eld_match.ballistic_coefficient}")
```

### Validation Testing

```python
from data.validation_data import ValidationSuite

# Run validation tests
suite = ValidationSuite()
results = []

for solution in suite.get_reference_solutions():
    result = suite.validate_calculation(engine, solution)
    results.append(result)
    
    if result.passed:
        print(f"✅ {solution.name}: PASSED")
    else:
        print(f"❌ {solution.name}: FAILED - Error: {result.error:.4f}s")

# Overall validation status
passed = sum(1 for r in results if r.passed)
total = len(results)
print(f"\nValidation: {passed}/{total} tests passed")
```

---

## Error Handling

### Exception Types

```python
class BallisticCalculationError(Exception):
    """Base exception for ballistic calculations."""
    pass

class InvalidInputError(BallisticCalculationError):
    """Invalid input parameters."""
    pass

class ConvergenceError(BallisticCalculationError):
    """Optimization failed to converge."""
    pass

class PhysicsViolationError(BallisticCalculationError):
    """Result violates physical laws."""
    pass
```

### Usage Example

```python
try:
    result = engine.calculate_bc_from_tof(
        muzzle_velocity=2000.0,  # Too high
        range_meters=914.4,
        time_of_flight=1.18,
        bullet=bullet,
        conditions=conditions
    )
except InvalidInputError as e:
    print(f"Invalid input: {e}")
except ConvergenceError as e:
    print(f"Calculation failed to converge: {e}")
except PhysicsViolationError as e:
    print(f"Result not physically reasonable: {e}")
```

---

## Performance Considerations

### Optimization Recommendations

1. **Use compiled physics functions** for hot paths
2. **Cache bullet database queries** for repeated lookups  
3. **Implement parallel processing** for Monte Carlo analysis
4. **Minimize GUI thread blocking** with background calculations
5. **Use appropriate integration tolerances** (1e-8 for most cases)

### Memory Management

```python
# Efficient trajectory calculation
@lru_cache(maxsize=128)
def cached_drag_coefficient(mach: float, model_type: str) -> float:
    """Cache frequently used drag coefficients."""
    return calculate_drag_coefficient(mach, model_type)

# Memory-efficient database loading
class LazyBulletDatabase:
    def __getitem__(self, manufacturer: str) -> List[Bullet]:
        """Load manufacturer data only when accessed."""
        if manufacturer not in self._cache:
            self._cache[manufacturer] = self._load_manufacturer(manufacturer)
        return self._cache[manufacturer]
```

---

This comprehensive API reference provides the foundation for both current monolithic usage and future modular development. All interfaces are designed to maintain backward compatibility while enabling advanced physics and performance features.
