# User Manual

Complete user guide for the Professional Ballistic Calculator, covering installation, basic usage, advanced features, and troubleshooting.

## Table of Contents

1. [Installation](#installation)
2. [Getting Started](#getting-started)
3. [Basic Ballistic Calculations](#basic-ballistic-calculations)
4. [Multi-Range Analysis](#multi-range-analysis)
5. [Custom Drag Models](#custom-drag-models)
6. [Validation Testing](#validation-testing)
7. [Advanced Features](#advanced-features)
8. [Data Management](#data-management)
9. [Troubleshooting](#troubleshooting)
10. [Tips and Best Practices](#tips-and-best-practices)

---

## Installation

### System Requirements

- **Operating System:** Windows 10/11, macOS 10.14+, or Linux Ubuntu 18.04+
- **Python:** Version 3.8 or higher
- **Memory:** 4GB RAM minimum, 8GB recommended
- **Disk Space:** 500MB for application and dependencies
- **Display:** 1280x720 minimum resolution

### Installation Steps

#### Option 1: Direct Download (Recommended)

1. Download the latest release from the GitHub repository
2. Extract the ZIP file to your desired location
3. Open a terminal/command prompt in the extracted folder
4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Run the application:

```bash
python bc_enhanced.py
```

#### Option 2: Git Clone (For Developers)

```bash
git clone https://github.com/SPSystemsAdmin/professional-ballistic-calculator.git
cd professional-ballistic-calculator
pip install -r requirements.txt
python bc_enhanced.py
```

#### Option 3: Virtual Environment (Recommended for Advanced Users)

```bash
python -m venv ballistic_env
# Windows:
ballistic_env\Scripts\activate
# macOS/Linux:
source ballistic_env/bin/activate

pip install -r requirements.txt
python bc_enhanced.py
```

### Dependencies

The application automatically installs these required packages:

- `customtkinter>=5.0.0` - Modern GUI framework
- `numpy>=1.21.0` - Numerical computations
- `scipy>=1.7.0` - Scientific computing and optimization
- `matplotlib>=3.4.0` - Plotting and visualization
- `pandas>=1.3.0` - Data analysis (future features)

---

## Getting Started

### First Launch

When you first run the application, you'll see:

1. **Splash Screen** - Loading animation while initializing
2. **Main Window** - Dark theme interface with sidebar navigation
3. **Ballistics View** - Default calculation interface

### Interface Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Professional Ballistic Calculator                         │
├─────────┬───────────────────────────────────────────────────┤
│ Sidebar │ Main Content Area                                 │
│         │                                                   │
│ [🔫] BC │ ┌─ Bullet Selection ─┐ ┌─ Environmental ─┐       │
│ [📊] AN │ │ Manufacturer:  ▼   │ │ Temp: [15] °C   │       │
│ [✅] VA │ │ Bullet:        ▼   │ │ Press:[29.92]"Hg│       │ 
│ [🎯] CU │ │ Weight: 168 gr     │ │ Humid:[50] %    │       │
│ [📝] HI │ │ BC: 0.523 (G1)     │ │ Alt: [0] ft     │       │
│         │ └─────────────────────┘ └─────────────────┘       │
│         │                                                   │
│         │ ┌─ Trajectory Data ─┐ ┌─ Results ──────┐         │
│         │ │ MV: [2650] fps    │ │ Calculated BC:  │         │
│         │ │ Range:[1000] yd   │ │ 0.523          │         │
│         │ │ TOF:[1.18] sec    │ │                │         │
│         │ │ [Calculate BC]    │ │ Form Factor:    │         │
│         │ └─────────────────────┘ │ 1.000          │         │
│         │                       └─────────────────┘         │
└─────────┴───────────────────────────────────────────────────┘
```

### Navigation

The sidebar provides access to five main views:

- **🔫 Ballistics** - Single trajectory BC calculations
- **📊 Analysis** - Multi-range BC optimization
- **✅ Validation** - Algorithm testing and verification
- **🎯 Custom Models** - User-defined drag curves
- **📝 History** - Calculation history and data export

---

## Basic Ballistic Calculations

### Single Point BC Calculation

This is the most common use case - calculating BC from measured time-of-flight data.

#### Step 1: Select Bullet

1. Click the **Manufacturer** dropdown
2. Choose from 15+ manufacturers (Hornady, Berger, Sierra, etc.)
3. Select specific bullet from the **Bullet** dropdown
4. Verify the displayed weight, diameter, and published BC

**Tip:** Use the search feature by typing in the bullet dropdown to quickly find specific bullets.

#### Step 2: Set Environmental Conditions

Environmental conditions significantly affect trajectory calculations:

- **Temperature:** Air temperature in °F or °C
- **Pressure:** Barometric pressure in inches Hg or hPa
- **Humidity:** Relative humidity percentage (0-100%)
- **Altitude:** Elevation above sea level in feet or meters

**Default Conditions:** ICAO Standard (59°F, 29.92" Hg, 0% humidity, sea level)

#### Step 3: Enter Trajectory Data

- **Muzzle Velocity (MV):** Initial projectile velocity
- **Range:** Distance to target
- **Time of Flight (TOF):** Measured flight time to target

**Units:** The application accepts both Imperial and Metric units and converts internally to SI units for calculations.

#### Step 4: Calculate

Click **Calculate BC** to run the calculation. For complex optimizations, a progress window will appear.

#### Understanding Results

The results panel shows:

- **Calculated BC:** Optimized ballistic coefficient
- **Form Factor:** Ratio of bullet's drag to standard projectile
- **Sectional Density:** Bullet weight vs cross-sectional area
- **Error Metrics:** Optimization convergence information

### Auto-Calculate Feature

When enabled, the application automatically recalculates TOF when you change:

- Bullet selection
- Muzzle velocity
- Environmental conditions
- Range

This provides instant feedback for "what-if" scenarios.

### Unit Conversions

The application supports multiple unit systems:

| Measurement | Imperial | Metric |
|-------------|----------|--------|
| Velocity | fps (feet/second) | m/s (meters/second) |
| Distance | yards | meters |
| Temperature | °F (Fahrenheit) | °C (Celsius) |
| Pressure | inches Hg | hPa (hectopascals) |
| Weight | grains | grams |

---

## Multi-Range Analysis

### When to Use Multi-Range Analysis

Multi-range analysis provides more accurate BC estimates by fitting trajectory data across multiple distances. Use this when:

- You have chronograph data at multiple ranges
- Single-point BC calculations show inconsistencies
- Developing precision loads for long-range shooting
- Validating published BC values

### Setting Up Multi-Range Analysis

1. Navigate to the **Analysis** view via the sidebar
2. Select your bullet and environmental conditions
3. Enter muzzle velocity from chronograph data

### Adding Range/TOF Pairs

For each measurement point:

1. Click **Add Range/TOF Pair**
2. Enter the **Range** (distance to measurement point)
3. Enter the **Time of Flight** measured at that range
4. Optionally enter **Velocity** if available from chronograph
5. Repeat for additional measurement points

**Recommended Ranges:**
- **Close Range:** 100-300 yards (establishes muzzle velocity)
- **Mid Range:** 500-800 yards (main optimization zone)  
- **Long Range:** 1000+ yards (validates supersonic/transonic transition)

### Running the Analysis

1. Ensure you have at least 3 measurement points
2. Click **Optimize Multi-Range BC**
3. The application will find the BC that best fits all measurement points

### Interpreting Results

The multi-range analysis provides:

- **Optimized BC:** Best-fit ballistic coefficient
- **RMS Error:** Root mean square error across all measurements
- **Individual Errors:** TOF error for each measurement point
- **Confidence Metrics:** Statistical confidence in the result

**Good Results:**
- RMS Error < 0.01 seconds
- Individual errors < 0.015 seconds  
- BC within 10% of published value

**Poor Results (Investigate Further):**
- RMS Error > 0.02 seconds
- Large systematic errors at long range
- BC significantly different from published value

### Troubleshooting Multi-Range Analysis

**Common Issues:**

1. **High RMS Error**
   - Check measurement accuracy
   - Verify environmental conditions were consistent
   - Ensure chronograph calibration

2. **Unrealistic BC Values**
   - Check range measurements for accuracy
   - Verify time-of-flight measurements
   - Consider atmospheric variations during testing

3. **Poor Long-Range Fit**
   - May indicate transonic effects
   - Consider using G7 instead of G1 drag model
   - Check for wind effects during measurement

---

## Custom Drag Models

### Understanding Drag Models

Standard drag models (G1, G7) are based on reference projectiles. Custom drag models allow you to define projectile-specific aerodynamic behavior.

### When to Use Custom Drag Models

- Working with non-standard projectile shapes
- Bullets not well-represented by G1/G7 models
- Research applications requiring precise modeling
- Validating manufacturer-specific drag data

### Creating a Custom Drag Model

1. Navigate to the **Custom Models** view
2. Click **Create New Model**
3. Enter a descriptive name for your model
4. Define the reference diameter

### Entering Drag Coefficient Data

You'll need drag coefficient vs Mach number data:

| Mach Number | Drag Coefficient |
|-------------|------------------|
| 0.0 | 0.295 |
| 0.5 | 0.285 |
| 1.0 | 0.320 |
| 1.5 | 0.365 |
| 2.0 | 0.385 |
| 2.5 | 0.390 |

**Data Sources:**
- Wind tunnel testing results
- CFD simulation output
- Manufacturer technical data
- Reverse-engineered from trajectory measurements

### Validation Requirements

The application validates custom drag models:

- Mach numbers must be monotonically increasing
- Drag coefficients must be positive
- Minimum 5 data points required
- Maximum Mach number should exceed expected flight envelope

### Using Custom Models

Once created, custom drag models appear in bullet selection and can be used for:

- Single-point BC calculations
- Multi-range analysis
- Trajectory predictions
- Comparative analysis with standard models

---

## Validation Testing

### Algorithm Verification

The validation suite ensures calculation accuracy by comparing results against published reference solutions.

### Running Validation Tests

1. Navigate to the **Validation** view
2. Click **Run All Tests** to execute the complete test suite
3. Individual tests can be run by clicking specific test buttons

### Reference Solutions

The validation suite includes:

#### Standard Test Cases
- **6.5 Creedmoor 140gr @ 1000yd:** TOF ≈ 1.18s
- **.308 Winchester 168gr @ 800yd:** TOF ≈ 0.93s  
- **300 Winchester Magnum 190gr @ 1500yd:** TOF ≈ 1.85s

#### Physics Consistency Tests
- Sectional density calculations
- Atmospheric model accuracy
- Drag coefficient interpolation
- Unit conversion verification

### Interpreting Validation Results

**Test Status Indicators:**

- ✅ **PASSED** - Error within acceptable tolerance
- ❌ **FAILED** - Error exceeds tolerance limits
- ⚠️ **WARNING** - Marginal performance, investigate

**Error Tolerances:**

- **Time of Flight:** ±0.01 seconds
- **Ballistic Coefficient:** ±0.005
- **Atmospheric Calculations:** ±0.1% relative error

### Troubleshooting Failed Tests

If validation tests fail:

1. **Check Installation:** Ensure all dependencies are current
2. **Verify Constants:** Physical constants may have been modified
3. **Update Software:** Download latest version
4. **Report Issues:** Submit bug report with system details

---

## Advanced Features

### Environmental Effects

#### Temperature Effects

Temperature affects trajectory through:

- **Air Density:** Lower temperature = higher density = more drag
- **Speed of Sound:** Affects Mach number calculations
- **Powder Temperature:** Influences muzzle velocity (not modeled)

#### Altitude Corrections

The ICAO standard atmosphere model accounts for:

- **Pressure Decrease:** ~1" Hg per 1000 ft elevation
- **Temperature Lapse:** ~3.5°F per 1000 ft elevation  
- **Air Density Changes:** Combined temperature/pressure effects

#### Humidity Effects

Humid air is less dense than dry air:

- **50% Humidity:** ~0.3% density reduction
- **100% Humidity:** ~0.6% density reduction at 70°F

### Coriolis Effects (Future Feature)

For very long-range calculations, the Earth's rotation causes trajectory deflection:

- **Northern Hemisphere:** Rightward deflection
- **Southern Hemisphere:** Leftward deflection
- **Magnitude:** Proportional to range and latitude

### Magnus Effects (Future Feature)

Spinning projectiles experience Magnus force:

- **Right-Hand Twist:** Downward force (reduces apparent BC)
- **Crosswind Sensitivity:** Spin-induced drift
- **Velocity Dependence:** Effects increase with velocity

---

## Data Management

### Bullet Database

#### Included Bullets

The application includes 700+ factory ammunition specifications from:

- Hornady (150+ bullets)
- Berger (120+ bullets)  
- Sierra (100+ bullets)
- Nosler (80+ bullets)
- Lapua (60+ bullets)
- Federal (50+ bullets)
- Barnes (40+ bullets)
- And more...

#### Adding Custom Bullets

To add bullets not in the database:

1. Navigate to **Custom Models** view
2. Click **Add Custom Bullet**
3. Enter complete specifications:
   - Name and manufacturer
   - Weight and diameter
   - Ballistic coefficient
   - Drag model type

#### Data Export

Calculation results can be exported as:

- **CSV files** for spreadsheet analysis
- **Text reports** for documentation
- **JSON data** for use in other applications

### History Tracking

The application maintains calculation history:

- **Recent Calculations** - Last 50 calculations
- **Session Data** - All calculations during current session
- **Favorites** - Save frequently used configurations

---

## Troubleshooting

### Common Issues

#### Application Won't Start

**Symptoms:** Error messages during launch, missing dependencies

**Solutions:**
1. Verify Python version: `python --version` (should be 3.8+)
2. Reinstall dependencies: `pip install -r requirements.txt --force-reinstall`
3. Check for conflicting Python installations
4. Try running from command line to see error messages

#### Calculations Taking Too Long

**Symptoms:** Progress windows appear for simple calculations

**Solutions:**
1. Close other applications to free memory
2. Reduce integration tolerance in settings
3. Check for extremely unusual input values
4. Restart application to clear memory leaks

#### Unrealistic Results

**Symptoms:** BC values outside expected ranges, impossible trajectories

**Solutions:**
1. Verify input data accuracy
2. Check unit conversions (fps vs m/s, etc.)
3. Confirm environmental conditions are reasonable
4. Compare with published reference data

#### GUI Display Issues

**Symptoms:** Overlapping widgets, missing buttons, display corruption

**Solutions:**
1. Check minimum resolution requirements (1280x720)
2. Update graphics drivers
3. Try different display scaling settings
4. Restart application

### Error Messages

#### "Optimization Failed to Converge"

This occurs when the BC optimization algorithm cannot find a solution:

**Causes:**
- Inconsistent measurement data
- Unrealistic input parameters
- Extreme environmental conditions

**Solutions:**
- Check measurement accuracy
- Verify all inputs are within physical bounds
- Try different initial BC estimate

#### "Invalid Drag Model Data"

Custom drag models must meet validation criteria:

**Causes:**
- Non-monotonic Mach number sequence
- Negative drag coefficients
- Insufficient data points

**Solutions:**
- Sort Mach numbers in ascending order
- Check drag coefficient values
- Add more data points across Mach range

#### "TOF Measurement Not Physically Reasonable"

The measured time-of-flight doesn't match trajectory physics:

**Causes:**
- Incorrect range measurement
- TOF measurement error
- Wrong bullet selection

**Solutions:**
- Double-check range to target
- Verify chronograph operation
- Confirm bullet specifications

### Performance Optimization

#### Memory Usage

For long calculation sessions:

1. Restart application periodically
2. Clear calculation history
3. Close unused views
4. Monitor system memory usage

#### Calculation Speed

To improve performance:

1. Reduce integration tolerance for rough estimates
2. Use simpler environmental models for batch calculations
3. Consider parallel processing for large datasets
4. Optimize custom drag model data point density

---

## Tips and Best Practices

### Measurement Best Practices

#### Chronograph Setup

- **Position:** 10-15 feet from muzzle
- **Lighting:** Avoid shadows and direct sunlight
- **Calibration:** Use known velocity ammunition for verification
- **Multiple Readings:** Take 5-10 shots for statistical validity

#### Range Measurement

- **GPS Devices:** Most accurate for long ranges
- **Laser Rangefinders:** Good for moderate distances
- **Surveying:** Required for precision work
- **Account for Slope:** Use horizontal distance, not line-of-sight

#### Environmental Monitoring

- **Temperature:** Measure at shooting location
- **Pressure:** Use calibrated barometer
- **Humidity:** Often overlooked but significant
- **Wind:** Minimal wind for accurate TOF measurement

### Calculation Guidelines

#### BC Calculation

- **Use multiple ranges** when possible for better accuracy
- **Verify against published data** as sanity check
- **Consider atmospheric variations** during measurement session
- **Document all measurement conditions** for repeatability

#### Model Selection

- **G1 Model:** Traditional for flat-base bullets
- **G7 Model:** Better for boat-tail match bullets
- **Custom Models:** Required for non-standard projectiles

#### Environmental Modeling

- **Standard Conditions:** Use ICAO standard for general comparisons
- **Actual Conditions:** Use measured conditions for field applications
- **Seasonal Variations:** Account for temperature/pressure changes

### Data Quality

#### Input Validation

Always verify:
- Bullet specifications match actual ammunition
- Velocity measurements are consistent
- Range measurements are accurate
- Environmental data is current

#### Result Verification

Check calculated results against:
- Published manufacturer data
- Independent ballistic software
- Field testing results
- Physics reasonableness tests

#### Documentation

Maintain records of:
- Measurement conditions and equipment
- Calculation parameters and results
- Observed field performance
- Equipment calibration dates

### Advanced Usage

#### Research Applications

- Use validation suite to verify algorithm accuracy
- Compare custom models with CFD data
- Validate against wind tunnel results
- Document uncertainty and error bounds

#### Commercial Applications

- Establish standard measurement protocols
- Create bullet database for product line
- Develop environmental correction procedures
- Implement quality control testing

#### Educational Use

- Demonstrate ballistic physics principles
- Explore environmental effect magnitudes
- Compare theoretical vs measured results
- Investigate aerodynamic phenomena

---

## Getting Help

### Documentation

- **User Manual:** Complete usage instructions (this document)
- **API Reference:** Programming interface documentation
- **Mathematical Reference:** Physics equations and methods
- **Development Guide:** Contributing and development information

### Support Channels

- **GitHub Issues:** Bug reports and feature requests
- **GitHub Discussions:** User questions and community support
- **Wiki:** Comprehensive documentation and tutorials
- **Email:** Direct contact for sensitive issues

### Contributing

The Professional Ballistic Calculator is open source. Contributions welcome:

- **Bug Reports:** Help improve software quality
- **Feature Requests:** Suggest new capabilities
- **Code Contributions:** Submit improvements via pull requests
- **Documentation:** Help improve user guides and references
- **Testing:** Provide additional validation data

---

This user manual provides comprehensive guidance for effective use of the Professional Ballistic Calculator. The software combines scientific rigor with user-friendly interfaces to deliver professional-grade ballistic calculations for shooting sports, research, and engineering applications.

---

*Last Updated: 2024 - Professional Ballistic Calculator v2.0*
