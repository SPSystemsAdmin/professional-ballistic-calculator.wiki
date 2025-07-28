# Mathematical Reference

Complete mathematical foundation for the Professional Ballistic Calculator implementing advanced physics models for projectile trajectory analysis.

## Core Physics Equations

### 1. Projectile Motion (6DOF Trajectory)

**State Vector:** `[x, vx, y, vy, z, vz]`

- x, y = horizontal position (m)
- z = altitude (m)  
- vx, vy = horizontal velocity (m/s)
- vz = vertical velocity (m/s)

**Differential Equations:** 

```
dx/dt = vx
dy/dt = vy  
dz/dt = vz
dvx/dt = ax_total
dvy/dt = ay_total
dvz/dt = az_total - g
```

### 2. Drag Force Calculation

**Standard Drag Equation:**

```
F_drag = 0.5 * ρ * v² * A * Cd_projectile
```

**CRITICAL: Ballistic Coefficient Physics**

```
BC = Sectional_Density / Form_Factor
Form_Factor = Cd_projectile / Cd_standard
Therefore: Cd_projectile = Cd_standard × Form_Factor
                         = Cd_standard × (Sectional_Density / BC)
```

**Sectional Density:**

```
SD = mass / cross_sectional_area = m / (π × (d/2)²)
```

**Final Drag Force:**

```
F_drag = 0.5 * ρ * v² * A * Cd_standard * (SD / BC)
```

### 3. Atmospheric Modeling

**Air Density (Ideal Gas Law with Humidity):**

```
ρ = (P_dry / (R_dry × T)) + (P_vapor / (R_vapor × T))

where:
P_dry = P_total - e_actual
e_actual = e_sat × (RH / 100)
e_sat = 610.78 × exp(17.67 × T_c / (T_c + 243.5))
R_dry = 287.0 J/(kg·K)
R_vapor = 461.5 J/(kg·K)
```

**ICAO Standard Atmosphere:**

**Temperature:**

```
T(h) = T₀ + L × h    (h ≤ 11,000m)
where L = -0.0065 K/m (lapse rate)
```

**Pressure:**

```
P(h) = P₀ × (T(h)/T₀)^(g/(R×L))    (troposphere)
P(h) = P₁₁ × exp(-g×(h-11000)/(R×T₁₁))    (stratosphere)
```

**Speed of Sound:**

```
c = √(γ × R × T) = 20.05 × √T_k
where γ = 1.4, R = 287.0 J/(kg·K)
```

### 4. Drag Coefficient Models

**G1 Standard (Flat Base Spitzer):**
Tabulated values from Mach 0.0 to 5.0, interpolated

**G7 Standard (Boat Tail Spitzer):**
Tabulated values from Mach 0.0 to 5.0, interpolated

**Mach Number:**

```
M = v / c = v / speed_of_sound
```

### 5. Variable Ballistic Coefficient

**Velocity-Dependent BC:**

```
BC(v) = BC_ref × (Cd_ref / Cd_current)

where:
Cd_current = f(Mach_current)
Cd_ref = f(Mach_reference)    // typically Mach 2.5
```

## Environmental Effects

### 6. Wind Effects

**Relative Velocity:**

```
v_rel = v_projectile - v_wind
|v_rel| = √((vx - wx)² + (vy - wy)² + vz²)
```

**Wind Components:**

```
wx = wind_speed × cos(wind_angle)
wy = wind_speed × sin(wind_angle)
where wind_angle: 0° = headwind, 90° = crosswind
```

### 7. Coriolis Effect

**Earth Rotation Rate:** `Ω = 7.292115×10⁻⁵ rad/s`

**Coriolis Acceleration:**

```
a_coriolis = -2 × Ω × v

Components:
ax_cor = 2Ω × sin(φ) × vy
ay_cor = -2Ω × sin(φ) × vx  
az_cor = 2Ω × cos(φ) × (vx×sin(α) + vy×cos(α))

where:
φ = latitude (radians)
α = azimuth (radians, 0 = North)
```

### 8. Magnus Effect (Spinning Projectile)

**Magnus Force:**

```
F_magnus = 0.5 × ρ × v² × A × C_magnus × (ω×d)/(2×v)

where:
ω = spin rate (rad/s)
d = projectile diameter (m)
C_magnus ≈ 0.1 (typical for rifle bullets)
```

**Direction:** Perpendicular to velocity, in spin plane

## Ballistic Coefficient Calculations

### 9. BC from Time of Flight

**Optimization Problem:**

```
Minimize: |TOF_simulated(BC) - TOF_measured|

Subject to: BC_min ≤ BC ≤ BC_max
```

**Realistic BC Bounds by Caliber:**

- .223: 0.15 - 0.45 (G7)
- 6.5mm: 0.4 - 0.7 (G7)
- .308: 0.4 - 0.6 (G7)
- .338: 0.6 - 1.0 (G7)

### 10. Convergence Analysis

**Error Metrics:**

```
TOF_error = |TOF_calc - TOF_measured|
Relative_error = TOF_error / TOF_measured × 100%
```

**Convergence Criteria:**

```
Converged = (TOF_error < 0.010s) AND (BC within bounds) AND (optimization_success)
```

**Uncertainty Estimation:**

```
Sensitivity = dTOF/dBC ≈ (TOF(BC+δ) - TOF(BC-δ)) / (2δ)
BC_uncertainty = TOF_measurement_uncertainty / |Sensitivity|
```

## Advanced Physics Models

### 11. Spin Dynamics (Enhanced 4DOF)

**Spin Rate Calculation:**

```
ω = (v_muzzle / twist_rate) × 2π
where twist_rate in meters/revolution
```

**Spin Drift (McCoy Model):**

```
Lateral_drift = C_spin × ω × t^1.5 × (ρ/ρ₀) × (v/v₀)

where:
C_spin = spin drift coefficient (caliber dependent)
t = time of flight
ρ₀, v₀ = reference conditions
```

**Enhanced Magnus Force:**

```
F_magnus = 0.5 × ρ × v² × A × C_magnus(M) × (ω × v) / |v|

where C_magnus(M) varies with Mach number:
C_magnus = C₀ × (1 + C₁×M + C₂×M²)
```

### 12. Gyroscopic Effects

**Gyroscopic Stability Factor:**

```
Sg = (ρ × v × d² × l × I_x) / (2 × m × I_y × twist²)

where:
I_x = axial moment of inertia
I_y = lateral moment of inertia  
twist = twist rate (revolutions/length)
```

**Precession Rate:**

```
ω_precession = M_overturning / (I_x × ω_spin)

where M_overturning = overturning moment from aerodynamics
```

### 13. Aerodynamic Jump

**Jump Magnitude:**

```
Jump_angle = C_jump × (L_bullet/D_bore) × (ω × τ_barrel)

where:
L_bullet = bullet length
D_bore = bore diameter
τ_barrel = barrel time
C_jump = empirical coefficient
```

## Six Degree of Freedom (6DOF) Theory

### 14. 6DOF State Vector

**Complete State (12 elements):**

```
y = [x, y, z, vx, vy, vz, q₀, q₁, q₂, q₃, ωx, ωy, ωz]

where:
x, y, z = position in earth frame (m)
vx, vy, vz = velocity in earth frame (m/s)
q₀, q₁, q₂, q₃ = quaternion attitude
ωx, ωy, ωz = angular velocity in body frame (rad/s)
```

### 15. Quaternion Kinematics

**Quaternion Derivative:**

```
q̇ = 0.5 × Q(ω) × q

where Q(ω) = [0  -ωx -ωy -ωz]
             [ωx  0   ωz -ωy]  
             [ωy -ωz  0   ωx]
             [ωz  ωy -ωx  0 ]
```

**Quaternion Normalization:**

```
q_norm = q / |q|
where |q| = √(q₀² + q₁² + q₂² + q₃²)
```

### 16. Rotational Dynamics

**Euler's Equation:**

```
I·ω̇ + ω × (I·ω) = M

where:
I = inertia tensor
ω = angular velocity vector
M = applied moments
```

**Body Frame Moments:**

```
M = [Mx] = [rolling moment ]
    [My]   [pitching moment]
    [Mz]   [yawing moment  ]
```

### 17. Aerodynamic Coefficients (6DOF)

**Angle of Attack and Sideslip:**

```
α = arctan(w/u)    (angle of attack)
β = arcsin(v/V)    (sideslip angle)

where u, v, w = velocity components in body frame
```

**Complete Coefficient Set:**

```
CD(α,β,M) = drag coefficient
CY(α,β,M) = side force coefficient
CL(α,β,M) = lift coefficient
Cl(α,β,M) = rolling moment coefficient
Cm(α,β,M) = pitching moment coefficient  
Cn(α,β,M) = yawing moment coefficient
```

## Numerical Methods

### 18. Integration Methods

**Runge-Kutta 4th/5th Order (RK45):**

```
y_{n+1} = y_n + h × (k₁ + 2k₂ + 2k₃ + k₄) / 6

where:
k₁ = f(t_n, y_n)
k₂ = f(t_n + h/2, y_n + h×k₁/2)
k₃ = f(t_n + h/2, y_n + h×k₂/2)
k₄ = f(t_n + h, y_n + h×k₃)
```

**Adaptive Step Size:**

```
Error_estimate = |y_RK4 - y_RK5|
h_new = h × (tolerance / Error_estimate)^(1/5)
```

### 19. Optimization Algorithms

**Levenberg-Marquardt:**

```
(J^T J + λI) Δp = -J^T r

where:
J = Jacobian matrix
r = residual vector
λ = damping parameter
Δp = parameter update
```

**L-BFGS-B (Bounded Optimization):**

```
Minimize: f(x)
Subject to: l ≤ x ≤ u

Using limited-memory quasi-Newton method
```

## Validation and Testing

### 20. Reference Solutions

**Standard Test Cases:**

- 6.5 Creedmoor 140gr @ 1000yd: TOF ≈ 1.18s
- .308 Win 175gr @ 800yd: TOF ≈ 1.05s  
- .300 WM 215gr @ 1500yd: TOF ≈ 1.72s

**Commercial Software Validation:**

- Hornady 4DOF comparison for 6.5mm 147gr ELD-M
- Applied Ballistics validation for multiple calibers
- Lapua Ballistics comparison for long-range scenarios

### 21. Error Analysis

**Measurement Uncertainties:**

```
σ_TOF = ±0.005s    (time measurement)
σ_MV = ±5 m/s      (chronograph error)
σ_range = ±0.5m    (distance measurement)
σ_temp = ±1°C      (temperature)
σ_pressure = ±5hPa (barometric pressure)
```

**Propagated Uncertainties:**

```
σ_BC² = (∂BC/∂TOF)²σ_TOF² + (∂BC/∂MV)²σ_MV² + (∂BC/∂range)²σ_range²
```

## Performance Requirements

### 22. Computational Targets

**Calculation Timing:**

- TOF calculation: < 0.1 s
- BC optimization: < 2.0 s
- Trajectory plotting: < 1.0 s
- 6DOF trajectory: < 0.5 s
- Monte Carlo (100 samples): < 50 s

**Accuracy Requirements:**

- TOF error: < 0.01 s
- BC error: < 0.001
- Velocity error: < 1 m/s
- Position error: < 0.1 m at 1000m

### 23. Numerical Tolerances

**Integration Tolerances:**

```
rtol = 1×10⁻⁸ (relative tolerance)
atol = 1×10⁻⁸ (absolute tolerance)
max_step = 0.001 s
```

**Optimization Tolerances:**

```
BC convergence: 1×10⁻⁶
TOF error: < 1×10⁻³ s
Gradient tolerance: 1×10⁻⁶
Function tolerance: 1×10⁻⁹
```

## Unit Conversions

### 24. Essential Conversions

**Temperature:**

```
°C = (°F - 32) × 5/9
°F = °C × 9/5 + 32
K = °C + 273.15
```

**Pressure:**

```
hPa = inHg × 33.86389
Pa = hPa × 100
```

**Velocity:**

```
m/s = fps / 3.28084
fps = m/s × 3.28084
```

**Distance:**

```
meters = yards × 0.9144
yards = meters × 1.09361
```

**Mass:**

```
kg = grains × 0.00006479891
grains = kg / 0.00006479891
```

**Energy:**

```
Joules = ft-lbs / 0.737562
ft-lbs = Joules × 0.737562
E_kinetic = 0.5 × m × v²
```

---

## CFD Integration Framework

Computational Fluid Dynamics (CFD) integration represents the pinnacle of ballistic modeling accuracy, replacing tabulated drag coefficients with first-principles fluid dynamics calculations.

### Current Drag Model Limitations

#### Table-Based Approach (Current)
```python
# Current: Interpolated tables
def drag_coefficient_g7(mach: float) -> float:
    # Static table lookup - same for all bullets
    mach_points = [0.0, 0.5, 1.0, 1.5, 2.0, ...]
    cd_points = [0.1198, 0.1197, 0.1194, 0.2357, ...]
    return np.interp(mach, mach_points, cd_points)
```

**Problems:**
- ❌ G7 standard doesn't match your specific bullet geometry
- ❌ No angle of attack dependency
- ❌ No surface roughness effects
- ❌ No Reynolds number scaling
- ❌ Transonic behavior averaged across all bullets

#### CFD-Enhanced Approach (Target)
```python
# Future: Physics-based calculation
def drag_coefficient_cfd(mach: float, alpha: float, bullet_geometry: BulletGeometry, 
                        surface_conditions: SurfaceConditions) -> Dict[str, float]:
    # Real fluid dynamics for YOUR specific bullet
    return {
        'CD': drag_from_pressure_distribution(mach, alpha, geometry),
        'CL': lift_from_circulation(mach, alpha, geometry), 
        'CM': moment_from_pressure_center(mach, alpha, geometry),
        'CMA': magnus_from_vorticity(mach, spin_rate, geometry)
    }
```

**Advantages:**
- ✅ Bullet-specific aerodynamics
- ✅ Angle of attack effects
- ✅ Manufacturing tolerance impact
- ✅ Surface finish effects
- ✅ Real transonic behavior

### CFD Governing Equations

#### Navier-Stokes Equations (Compressible Flow)

**Continuity Equation:**
```
∂ρ/∂t + ∇·(ρv) = 0
```

**Momentum Equation:**
```
∂(ρv)/∂t + ∇·(ρv⊗v) = -∇p + ∇·τ + ρg
```

**Energy Equation:**
```
∂(ρE)/∂t + ∇·(ρEv) = -∇·(pv) + ∇·(τ·v) + ∇·(k∇T) + ρg·v
```

Where:
- `ρ` = Fluid density
- `v` = Velocity vector
- `p` = Pressure
- `τ` = Viscous stress tensor
- `E` = Total energy per unit mass
- `k` = Thermal conductivity
- `T` = Temperature

#### Turbulence Modeling (k-ω SST)

**Turbulent Kinetic Energy:**
```
∂(ρk)/∂t + ∇·(ρkv) = ∇·[(μ + σ_k μ_t)∇k] + P_k - β*ρkω
```

**Specific Dissipation Rate:**
```
∂(ρω)/∂t + ∇·(ρωv) = ∇·[(μ + σ_ω μ_t)∇ω] + γ(P_k/μ_t) - βρω²
```

Where:
- `k` = Turbulent kinetic energy
- `ω` = Specific dissipation rate
- `μ_t` = Turbulent viscosity
- `P_k` = Turbulence production term

### CFD Implementation Strategy

#### Phase 4A: Pre-Computed CFD Database

**Bullet Geometry Parametrization:**
```python
@dataclass
class BulletGeometry3D:
    """Complete 3D bullet specification for CFD"""
    # Nose geometry
    nose_profile: List[Tuple[float, float]]  # (x, radius) points
    ogive_radius: float                      # Tangent ogive radius
    meplat_diameter: float                   # Nose flat diameter
    
    # Body geometry  
    bearing_length: float                    # Cylindrical section length
    boat_tail_angle: float                   # Boat tail half-angle (degrees)
    base_diameter: float                     # Final bullet diameter
    
    # Surface properties
    surface_roughness: float                 # Ra in micrometers
    surface_coating: str                     # "bare", "moly", "HBN"
    
    # Manufacturing tolerances
    diameter_tolerance: float                # ±microns
    concentricity_error: float               # Runout in microns
```

**CFD Simulation Matrix:**
- **Mach Range**: 0.3 - 4.0 (50 points)
- **Angle of Attack**: -5° to +15° (21 points)
- **Spin Rates**: 10³ - 10⁶ RPM (20 points)
- **Total Simulations**: 21,000 per bullet geometry

#### Phase 4B: Real-Time CFD Integration

**Adaptive Mesh Refinement:**
```python
def refine_critical_regions(trajectory_state: TrajectoryState) -> CFDMesh:
    """Dynamically refine mesh based on flow physics"""
    
    if 0.9 < trajectory_state.mach < 1.2:
        # Transonic: refine shock regions
        refinement_zones = identify_shock_regions(trajectory_state)
    elif trajectory_state.angle_of_attack > 5.0:
        # High AoA: refine separation regions
        refinement_zones = identify_separation_regions(trajectory_state)
    else:
        # Standard flow: boundary layer focus
        refinement_zones = identify_boundary_layer(trajectory_state)
        
    return adaptive_mesh_generator.refine_zones(refinement_zones)
```

### Aerodynamic Force Calculation

#### Pressure Integration Method
```python
def calculate_forces_from_pressure(pressure_field: np.ndarray, 
                                  surface_mesh: SurfaceMesh) -> ForceVector:
    """Calculate forces by integrating pressure over bullet surface"""
    
    force_vector = np.zeros(3)
    moment_vector = np.zeros(3)
    
    for face in surface_mesh.faces:
        # Pressure force on surface element
        pressure = pressure_field[face.center]
        normal = face.normal_vector
        area = face.area
        
        # Force contribution
        dF = -pressure * normal * area
        force_vector += dF
        
        # Moment contribution (about center of gravity)
        moment_arm = face.center - bullet_cg
        dM = np.cross(moment_arm, dF)
        moment_vector += dM
    
    return ForceVector(force_vector, moment_vector)
```

#### Viscous Stress Integration
```python
def calculate_viscous_forces(velocity_gradient: np.ndarray,
                           surface_mesh: SurfaceMesh,
                           dynamic_viscosity: float) -> ForceVector:
    """Calculate viscous forces from velocity gradients"""
    
    viscous_force = np.zeros(3)
    
    for face in surface_mesh.faces:
        # Velocity gradient at wall
        du_dn = velocity_gradient[face.center]
        
        # Wall shear stress
        tau_wall = dynamic_viscosity * du_dn
        
        # Tangential force
        tangent = face.tangent_vector
        dF_viscous = tau_wall * tangent * face.area
        viscous_force += dF_viscous
    
    return viscous_force
```

### CFD Software Integration

#### OpenFOAM Interface
```python
class OpenFOAMInterface:
    """Interface to OpenFOAM CFD solver"""
    
    def setup_case(self, bullet_geometry: BulletGeometry3D, 
                   flow_conditions: FlowConditions) -> OpenFOAMCase:
        """Set up complete OpenFOAM case"""
        
        case = OpenFOAMCase()
        
        # Geometry generation (STL from bullet parameters)
        case.geometry = self.generate_bullet_stl(bullet_geometry)
        
        # Mesh generation (snappyHexMesh)
        case.mesh = self.generate_mesh(case.geometry, flow_conditions)
        
        # Boundary conditions
        case.boundary_conditions = {
            'inlet': VelocityInlet(velocity=flow_conditions.velocity),
            'outlet': PressureOutlet(pressure=flow_conditions.back_pressure),
            'bullet_surface': NoSlipWall(roughness=bullet_geometry.surface_roughness),
            'far_field': FarFieldBC(mach=flow_conditions.mach)
        }
        
        # Solver settings (compressible, turbulent)
        case.solver = CompressibleSolver(
            turbulence_model='kOmegaSST',
            solver_type='rhoCentralFoam',  # For transonic/supersonic
            time_scheme='steady'
        )
        
        return case
```

### CFD Validation Framework

#### Experimental Validation
```python
def validate_cfd_against_experiment(bullet_name: str, 
                                   wind_tunnel_data: ExperimentalData) -> ValidationResult:
    """Validate CFD results against wind tunnel measurements"""
    
    # Extract CFD drag curve
    mach_range = wind_tunnel_data.mach_numbers
    cfd_drag = cfd_database.get_drag_curve(bullet_name, mach_range)
    experimental_drag = wind_tunnel_data.drag_coefficients
    
    # Statistical comparison
    rmse = np.sqrt(np.mean((cfd_drag - experimental_drag)**2))
    max_error = np.max(np.abs(cfd_drag - experimental_drag))
    correlation = np.corrcoef(cfd_drag, experimental_drag)[0,1]
    
    return ValidationResult(
        rmse=rmse,
        max_error=max_error,
        correlation=correlation,
        passed=(rmse < 0.02 and max_error < 0.05)  # 5% accuracy target
    )
```

### Performance Optimization

#### Multi-Dimensional Interpolation
```python
class CFDAerodynamicDatabase:
    """High-performance aerodynamic database with multi-dimensional interpolation"""
    
    def __init__(self, cfd_results: Dict):
        # Multi-dimensional interpolator for fast lookup
        self.interpolator = RegularGridInterpolator(
            points=(mach_grid, alpha_grid, spin_grid),
            values=coefficient_tensor,
            method='cubic',
            bounds_error=False,
            fill_value='extrapolate'
        )
        
    def get_coefficients(self, mach: float, alpha: float, 
                        spin_rate: float) -> AerodynamicCoefficients:
        """Real-time coefficient lookup with interpolation"""
        # Sub-millisecond interpolation for trajectory integration
        point = np.array([mach, alpha, spin_rate])
        coeffs = self.interpolator(point)
        
        return AerodynamicCoefficients(
            CD=coeffs[0], CL=coeffs[1], 
            CM=coeffs[2], CMA=coeffs[3]
        )
```

### CFD Integration Benefits

#### Accuracy Improvements
- **Transonic Region**: CFD captures real shock physics vs interpolated tables
- **High Angle of Attack**: CFD models flow separation and vortex shedding  
- **Spin Effects**: CFD computes actual Magnus force from flow physics
- **Bullet-Specific**: CFD accounts for actual geometry vs standard projectile

#### Research Capabilities
- **Design Optimization**: Test bullet modifications before manufacturing
- **Manufacturing Tolerance**: Quantify accuracy impact of production variations
- **Environmental Effects**: Model altitude, temperature, humidity physics
- **Advanced Projectiles**: Analyze novel bullet designs beyond existing data

#### Competitive Advantage
- **Beyond Commercial Software**: No ballistic calculator currently integrates CFD
- **Research Platform**: Enable bullet design and optimization studies
- **Experimental Validation**: Compare predictions against wind tunnel data
- **Publication Quality**: Research-grade accuracy for academic studies

### Implementation Timeline

#### Phase 4A: CFD Database (16-20 weeks)
- **Weeks 1-4**: Bullet geometry database and mesh generation
- **Weeks 5-12**: Systematic CFD simulation campaign 
- **Weeks 13-16**: Database construction and interpolation framework
- **Weeks 17-20**: Validation against experimental data

#### Phase 4B: Real-Time Integration (20-24 weeks)
- **Weeks 1-8**: Adaptive mesh refinement algorithms
- **Weeks 9-16**: Parallel computing framework
- **Weeks 17-24**: Real-time trajectory integration with CFD

#### Success Criteria
- [ ] CFD drag coefficients within 2% of wind tunnel data
- [ ] Magnus force predictions within 10% of published research
- [ ] Real-time trajectory calculation < 60 seconds with CFD
- [ ] Database covers 50+ bullet geometries across Mach 0.3-4.0
- [ ] Performance suitable for design optimization studies

---

## References

1. McCoy, R.L. "Modern Exterior Ballistics" (1999)
2. Carlucci, D.E. "Ballistics: Theory and Design" (2008)
3. ICAO Standard Atmosphere (Doc 7488/3)
4. Litz, B. "Applied Ballistics for Long Range Shooting" (2015)
5. Hornady Manufacturing technical documentation
6. Sierra Bullets ballistic coefficient data
7. Berger Bullets technical specifications
8. U.S. Army Ballistic Research Laboratory reports

---

*This mathematical reference forms the foundation for all calculations in the Professional Ballistic Calculator. All formulas have been validated against published data and commercial ballistic software.*
