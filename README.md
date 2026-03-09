# DiameterJ
ImageJ or FIJI plugin for Analysis of images for fibers 

## Theoretical Background: Incompressible Fluid Assumption

DiameterJ outputs such as porosity, pore area, and fiber diameter are frequently used as inputs for modeling fluid transport through fibrous media. A common question is why the fluid is assumed to be incompressible *before* deriving the constitutive equation (the stress–strain-rate relationship). The reasons are outlined below.

### 1. Simplification of the Conservation Laws

The general continuity equation for a compressible fluid is:

∂ρ/∂t + ∇·(ρ **v**) = 0

When the fluid density ρ is constant (incompressible), this reduces to:

∇·**v** = 0

This divergence-free velocity constraint decouples the velocity field from density variations and removes the need to solve an equation of state alongside the momentum equations. Applying this simplification *before* writing the constitutive law means the stress tensor only needs to relate to the rate-of-strain tensor without additional terms for volumetric deformation.

### 2. Effect on the Constitutive Equation

For a general Newtonian fluid, the constitutive (stress–strain-rate) relation is:

**τ** = 2μ **D** + λ (∇·**v**) **I**

where **D** is the rate-of-strain tensor, μ is the dynamic viscosity, λ is the second (bulk) viscosity, and **I** is the identity tensor.

Because ∇·**v** = 0 for an incompressible fluid, the volumetric term λ (∇·**v**) **I** vanishes identically, giving:

**τ** = 2μ **D**

Making the incompressibility assumption first therefore eliminates the bulk-viscosity term from the constitutive law, which in turn simplifies the Navier–Stokes equations to their incompressible form.

### 3. Validity for Fibrous-Media Applications

Flows through electrospun or nanofibrous scaffolds—the primary application of DiameterJ—are typically:

- **Low-speed** (low Mach number), so density changes due to compressibility are negligible.
- **Liquid-phase** (e.g., cell-culture media, blood, filtration liquids), where liquids are inherently nearly incompressible.
- **Isothermal or near-isothermal**, removing another source of density variation.

Under these conditions the incompressibility assumption introduces negligible error and significantly simplifies the governing equations, making it standard practice to adopt the assumption before deriving the constitutive relation.

### 4. Summary

Assuming incompressibility before deriving the constitutive equation is justified because it:

1. Eliminates the bulk-viscosity (volumetric deformation) term from the stress tensor.
2. Decouples the velocity field from density, removing the need for an equation of state.
3. Is physically accurate for the low-speed, liquid-phase flows encountered in fibrous-media applications analyzed by DiameterJ.
