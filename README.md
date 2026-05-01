# Root Space Arithmetic (RSA) — A Mathematical Framework for Music

Root Space Arithmetic (RSA) is a discrete algebraic framework that models
melody, harmony, and modulation over cyclic groups ℤₙ.

We prove that:
- Tonal melodies decompose into PT + Fibonacci + residual components
- Cadential strength arises from semitone resolution to tonic
- Circle of fifths is the optimal modulation path
- Counterpoint rules emerge from energy minimization

## Experimental Validation
- Tonal melodies show lower residual energy than random sequences
- Hybrid RSA predictors outperform baseline random models
- Voice-leading energy is minimized under contrary motion

- ## Key Results

| Experiment | Result |
|----------|--------|
| Decomposition | Tonal residual < Random (+4.4%) |
| Drift | Tonal melodies return to tonic more often |
| Prediction | Hybrid RSA > PT/Fib > Random |
| Cadence | Semitone → tonic confirmed |
| Modulation | Fifths maximize overlap |
- 
## Contents
- rsa_experiments.py : Full experiment suite
- figures/ : Generated plots
- paper/ : Companion paper LaTeX

## Usage
Run:
python rsa_experiments.py
