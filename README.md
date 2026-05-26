# dds_release_kinetics_fitter
Drug Delivery Systems Release Kinetics Fitter

In Vitro Release Kinetics Curve Fitter

*Automated mathematical modeling for physical pharmacy and advanced drug delivery systems.*

## Why I Built This

Throughout my career developing complex drug delivery systems—from synthesizing hybrid glycopolymer-PLGA nanoparticles for oncology applications to evaluating the *in vitro* performance of thermosensitive ophthalmic/dermatological gels—understanding the precise mechanism of drug release has been critical. 

Often, formulators rely on cumbersome Excel templates to manually calculate and plot $R^2$ values across different kinetic models. I built this Python utility to automate the evaluation of dissolution data. By instantly fitting experimental data to standard physical pharmacy models, this tool accelerates formulation development and provides deep insights into the physical mechanisms governing API release.

---

## Features

* **Interactive Data Ingestion:** Easily input time points and cumulative % release data directly via the command line.
* **Multi-Model Evaluation:** The script utilizes non-linear least squares optimization (`scipy.optimize`) to simultaneously fit your data to four distinct models.
* **Automated Mechanism Profiling:** Extracts the diffusional exponent ($n$) from the Korsmeyer-Peppas fit to automatically classify the transport mechanism (e.g., Fickian diffusion vs. anomalous transport).
* **Publication-Ready Visualization:** Automatically generates a 2x2 grid plotting the experimental data against the predicted curves for visual comparison, highlighting the best-fitting model.

---

## Mathematical Models Evaluated

The tool evaluates the following kinetic models, where $Q_t$ is the cumulative percentage of drug released at time $t$:

* **Zero-Order Kinetics:** Ideal for prolonged-release systems where release is independent of concentration.
  $$Q_t = K_0 t$$
* **First-Order Kinetics:** Applies to porous matrices where release is concentration-dependent.
  $$Q_t = 100(1 - e^{-K_1 t})$$
* **Higuchi Model:** Describes drug release from an insoluble matrix as a square root of a time-dependent process based on Fickian diffusion.
  $$Q_t = K_H t^{1/2}$$
* **Korsmeyer-Peppas Model:** A comprehensive model used to analyze the release of pharmaceutical polymeric dosage forms when the release mechanism is not well known.
  $$Q_t = K_{KP} t^n$$
  *Where $n$ is the diffusional exponent governing the release mechanism.*

---
