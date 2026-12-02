# RLC Band-Pass and Band-Stop Filter Analysis

This project models, simulates, and analyzes second-order RLC band-pass and band-stop (notch) filters. It is based on a MATLAB/Simulink open-ended laboratory report and includes the filter circuit diagrams, transfer functions, pole-zero analysis, frequency response, and Bode plots.

<p>
  <img src="docs/images/band-pass-circuit.png" alt="RLC band-pass filter circuit" width="49%">
  <img src="docs/images/band-stop-circuit.png" alt="RLC band-stop filter circuit" width="49%">
</p>

## Project Structure

```text
SNS/
├── README.md
└── docs/
    ├── band-pass-band-stop-filter-report.pdf
    ├── band-pass-band-stop-filter-report.docx
    └── images/
        ├── band-pass-circuit.png
        ├── band-stop-circuit.png
        ├── report-page-1.png
        ├── ...
        └── report-page-6.png
```

## Project Files

- [`docs/band-pass-band-stop-filter-report.pdf`](docs/band-pass-band-stop-filter-report.pdf) - complete submitted report
- [`docs/band-pass-band-stop-filter-report.docx`](docs/band-pass-band-stop-filter-report.docx) - editable report
- [`docs/images/band-pass-circuit.png`](docs/images/band-pass-circuit.png) - band-pass Simulink circuit
- [`docs/images/band-stop-circuit.png`](docs/images/band-stop-circuit.png) - band-stop Simulink circuit

## Objective

The objective is to investigate a linear time-invariant (LTI) RLC system by:

- Modeling the second-order differential equations
- Designing suitable RLC circuitry
- Deriving transfer functions
- Finding poles and zeros
- Calculating cutoff frequency and bandwidth
- Plotting pole-zero maps and Bode plots
- Comparing band-pass and band-stop frequency responses

## Band-Pass Filter

A band-pass filter allows frequencies in a selected passband to pass while attenuating lower and higher frequencies.

The transfer function used in the report is:

```text
H(s) = sL / (LC*s^2 + Rs + 1)
```

Its differential-equation model is:

```text
LC d^2y/dt^2 + R dy/dt + y(t) = L dx/dt
```

The analysis includes:

- Transfer function
- Pole-zero plot
- Magnitude and phase Bode plots
- Lower and upper cutoff frequencies
- Passband bandwidth

![Band-pass circuit diagram](docs/images/band-pass-circuit.png)

## Band-Stop Filter

A band-stop filter, or notch filter, attenuates a selected range of frequencies while allowing frequencies outside that range to pass.

The transfer function used in the report is:

```text
H(s) = (LC*s^2 + 1) / (LC*s^2 + Rs + 1)
```

Its differential-equation model is:

```text
LC d^2y/dt^2 + RC dy/dt + y(t) = LC d^2x/dt^2 + x(t)
```

The analysis includes:

- Transfer function
- Pole-zero plot
- Magnitude and phase Bode plots
- Rejection bandwidth
- Center or cutoff frequency behavior

![Band-stop circuit diagram](docs/images/band-stop-circuit.png)

## Analysis Performed

The report uses MATLAB/Simulink to study the two LTI systems and provide:

1. Circuit topology for each RLC filter
2. Component parameter selection
3. Frequency-domain transfer functions
4. Pole-zero locations
5. Bode magnitude and phase plots
6. Cutoff frequency calculations
7. Bandwidth calculations

## Reproducing the Results

The submitted files contain the Simulink circuit images and report plots. To reproduce the analysis in MATLAB:

1. Open MATLAB with Simulink.
2. Create a second-order transfer function for the selected RLC component values.
3. Use `bode(H)` for magnitude and phase response.
4. Use `pzmap(H)` for pole-zero locations.
5. Calculate cutoff frequencies from the magnitude response.
6. Calculate bandwidth from the filter passband or stopband edges.

Example MATLAB skeleton:

```matlab
R = 100;
L = 1e-3;
C = 1e-6;

numerator = [L 0];
denominator = [L*C R 1];

bandPass = tf(numerator, denominator);

bode(bandPass);
grid on;

pzmap(bandPass);
grid on;
```

Replace `R`, `L`, and `C` with the component values used in the submitted circuit before reproducing the exact plots.

## Report Preview

![Report preview](docs/images/report-page-1.png)

## Tools

- MATLAB
- Simulink
- RLC circuit analysis
- Laplace-domain transfer functions
- Bode plot analysis
- Pole-zero analysis
