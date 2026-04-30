# DSE Physics Calculator

A single-file, offline web app that auto-solves HKDSE Physics formulas. Enter every value you know — leave the rest blank. The solver runs every formula across every topic in one go, fills in whatever it can derive, and shows the rearranged equation it used for each result.

No build step, no dependencies, no server. Just open the HTML file in a browser.

## Usage

Open `DSE-Physics-Calculator.html` in any modern browser (Chrome, Safari, Firefox, Edge).

1. Type the values you know in any of the input fields. Leave the rest blank.
2. Pick the unit next to each input — values are converted to SI automatically.
3. Press **Calculate** (or hit Enter). Derived values appear with the rearranged equation used.

Inputs are grouped by topic (Kinematics, Force / Energy / Power, Circular / Gravitation, DC, Electric Field, Heat, Gas, Waves, Lens, Atomic, Radioactivity) for findability only — there is no topic to "select." The solver is global, so a single set of inputs may cascade across multiple topics. The search box at the top of the page filters variables live (try "wavelength", "charge", "λ").

### Example

Type `m = 0.5 kg`, `v = 4 m/s`. Press Calculate → the solver derives:

```
p    = 2          p = m v
Eₖ   = 4          Eₖ = ½ m v²
λ_dB = 3.31e-34   λ_dB = h / p
```

A single mass + speed cascades across momentum, kinetic energy, and the de Broglie wavelength.

## Topics covered

| Topic | Equations |
|---|---|
| Kinematics | `v = u + at`, `s = ut + ½at²`, `v² = u² + 2as`, `s = ½(u+v)t` |
| Force / Energy / Power | `F = ma`, `p = mv`, `F = Δp/Δt`, `W = Fs`, `Eₖ = ½mv²`, `Eₚ = mgh`, `P = W/t`, `P = Fv` |
| Circular Motion | `v = rω`, `ω = 2πf`, `T = 1/f`, `a = v²/r`, `a = ω²r` |
| Gravitation | `Fᵍ = GMm/r²`, `g = GM/r²`, `U = −GMm/r` |
| DC Electricity | `V = IR`, `P = VI`, `P = I²R`, `P = V²/R`, `Q = It` |
| Electric Field | `Fₑ = Q₁Q₂/(4πε₀r²)`, `E = Q/(4πε₀r²)`, `E = V/d` |
| Heat & Latent | `E = mcΔT`, `E = lΔm` |
| Ideal Gas | `pV = nRT` |
| Waves | `v = fλ`, `T = 1/f`, `Δy = λD/a` |
| Thin Lens | `1/u + 1/v = 1/f`, `P = 1/f` |
| Atomic / Photon | `E = hf`, `E = hc/λ`, `KEₘₐₓ = hf − φ`, `λ_dB = h/p` |
| Radioactivity | `N = N₀e^(−kt)`, `t½ = ln2/k`, `A = kN` |

## How the solver works

There is one master list of physical quantities, each with a unique ID. Variables that are physically the same quantity share one ID across topics — so `m`, `v`, `a`, `F`, `r`, `t`, `f`, `λ`, `p`, voltage `V`, etc. chain freely. Where the same symbol means different things in different contexts (period `T` vs absolute temperature `T`, frequency `f` vs focal length `f`, mechanical power `P` vs lens power `P`, voltage `V` vs volume `V`, lens `u`/`v` vs kinematic `u`/`v`), the calculator gives each its own input row.

The solve loop:

1. Treat your inputs as the initial set of known values (after unit conversion to SI).
2. Scan every formula. If a formula has exactly one unknown variable, solve it and add it to the known set.
3. Repeat until no new values are derived.

This is what lets a single `m, v` input produce momentum, kinetic energy, and de Broglie wavelength all at once.

## Unit handling

Inputs accept common alternate units and are converted to SI before solving. Examples:

- length: m, cm, mm, km, nm, μm
- time: s, ms, min, h, day, year
- velocity: m/s, km/h, cm/s
- mass: kg, g, mg, t
- energy: J, kJ, MJ, eV, keV, MeV
- charge: C, mC, μC, nC, e
- voltage: V, mV, kV
- temperature (absolute): K, °C
- angular speed: rad/s, rev/s, rpm
- decay constant: 1/s, 1/min, 1/h, 1/year

Outputs are always shown in SI base units.

## Limitations

- Not every formula on the HKDSE list is included yet (missing: Stefan's law, transformers, conduction `Q/t`, U-value, Rayleigh criterion, hydrogen energy levels, magnetic-field formulas, Doppler effect, intensity level, acoustic impedance, wind-turbine power).
- `v² = u² + 2as` returns the positive root when solving for `v` or `u`. If the physical answer is negative, interpret the sign from context.
- The thin-lens equation uses the real-positive sign convention.
- Because the solver is global, mixing values from two unrelated problems in one go can produce mathematically valid but physically meaningless results. Clear inputs between problems.

## Project structure

```
physics-calculator/
├── DSE-Physics-Calculator.html   # the entire app — HTML, CSS, JS in one file
└── README.md
```

## Adding a new formula

Open the HTML file and find the `VARS` and `FORMULAS` arrays.

1. If your formula needs a new physical quantity that isn't already in `VARS`, add an entry there with a unique `id`, display `sym`, `label`, unit `group`, `defaultUnit`, and `cat` (category for grouping in the UI).
2. Append a new entry to `FORMULAS`:

```js
{
  eq: "v = u + at",
  vars: ["v", "u", "a", "t"],
  solve: {
    v: k => k.u + k.a * k.t,
    u: k => k.v - k.a * k.t,
    a: k => (k.v - k.u) / k.t,
    t: k => (k.v - k.u) / k.a,
  },
  show: {
    v: "v = u + at",
    u: "u = v − a t",
    a: "a = (v − u) / t",
    t: "t = (v − u) / a",
  },
}
```

The `solve` map gives the engine a closed-form expression for any variable in the equation. The `show` map gives the rearranged formula text shown in the results panel.

## License

MIT.