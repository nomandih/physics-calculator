# DSE Physics Calculator

A single-file, offline web app that auto-solves HKDSE Physics formulas. Enter the values you know, leave the rest blank — it works through every relevant equation, fills in whatever it can derive, and shows the rearranged formula it used for each result.

No build step, no dependencies, no server. Just open the HTML file in a browser.

## Usage

Open `DSE-Physics-Calculator.html` in any modern browser (Chrome, Safari, Firefox, Edge).

1. Pick a topic tab (Rectilinear Motion, Force / Energy / Power, Circular Motion, etc.).
2. Type the values you know. Leave unknowns blank.
3. Pick the unit next to each input — values are converted to SI automatically.
4. Press **Calculate** (or hit Enter). Derived values appear with the rearranged equation used.

### Example

Rectilinear Motion tab — given `u = 0 m/s`, `v = 20 m/s`, `t = 4 s`:

```
a = 5         a = (v − u) / t
s = 40        s = ½(u + v) t
```

## Topics covered

| Tab | Equations |
|---|---|
| Rectilinear Motion | `v = u + at`, `s = ut + ½at²`, `v² = u² + 2as`, `s = ½(u+v)t` |
| Force / Energy / Power | `F = ma`, `p = mv`, `F = Δp/Δt`, `W = Fs`, `Eₖ = ½mv²`, `Eₚ = mgh`, `P = W/t`, `P = Fv` |
| Circular Motion | `v = rω`, `ω = 2πf`, `T = 1/f`, `a = v²/r`, `a = ω²r`, `F = ma` |
| Gravitation | `F = GMm/r²`, `g = GM/r²`, `U = −GMm/r` |
| DC Electricity | `V = IR`, `P = VI`, `P = I²R`, `P = V²/R`, `Q = It` |
| Electric Field | `F = Q₁Q₂/(4πε₀r²)`, `E = Q/(4πε₀r²)`, `E = V/d` |
| Heat & Latent | `E = mcΔT`, `E = lΔm` |
| Ideal Gas | `pV = nRT` |
| Waves | `v = fλ`, `T = 1/f`, `Δy = λD/a` |
| Thin Lens | `1/u + 1/v = 1/f`, `P = 1/f` |
| Atomic / Photon | `E = hf`, `c = fλ`, `KEmax = hf − φ`, `p = mv`, `λ = h/p` |
| Radioactivity | `N = N₀e^(−kt)`, `t½ = ln2/k`, `A = kN` |

## How the solver works

Each topic owns a list of formulas. For every formula, the engine knows how to solve for any of its variables. The loop:

1. Treat your inputs as the initial set of known values.
2. Scan every formula. If a formula has exactly one unknown variable, solve it and add it to the known set.
3. Repeat until no new values are derived.

This means a single input can cascade — e.g. solving `v` from kinematics could feed into a kinetic-energy calculation if both lived in the same topic.

## Unit handling

Inputs accept common alternate units and are converted to SI before solving. Examples:

- length: m, cm, mm, km
- time: s, ms, min, h
- velocity: m/s, km/h, cm/s
- mass: kg, g, mg, t
- energy: J, kJ, MJ, eV
- charge: C, mC, μC, nC
- voltage: V, mV, kV
- temperature (absolute): K, °C
- wavelength: m, nm, μm, mm, cm
- and more

Outputs are always shown in SI base units.

## Limitations

- Not every formula on the HKDSE list is included yet (missing: Stefan's law, transformers, conduction `Q/t`, U-value, Rayleigh criterion, hydrogen energy levels, magnetic-field formulas, Doppler effect, intensity level, acoustic impedance, wind-turbine power).
- `v² = u² + 2as` returns the positive root when solving for `v` or `u`. If the physical answer is negative, interpret the sign from context.
- The thin-lens equation uses the real-positive sign convention.
- Cross-topic chaining is not wired up — solving in the kinematics tab does not auto-feed values into the energy tab.

## Project structure

```
DSE-Physics-Calculator/
├── DSE-Physics-Calculator.html   # the entire app — HTML, CSS, JS in one file
└── README.md
```

## Adding a new formula

Open the HTML file and find the `TOPICS` array. Each topic looks like this:

```js
{
  id: "kin",
  name: "Rectilinear Motion",
  vars: [
    { id: "u", label: "initial velocity", sym: "u", group: "velocity", defaultUnit: "m/s" },
    // ...
  ],
  formulas: [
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
    },
  ],
}
```

To add a formula: append a new object to `formulas` with rearranged solvers for each variable you want the engine to be able to derive.

## License

MIT.
