# Cryostat cooldown as a time-varying RC circuit: forecasting and fault detection

A small learning project on two ML questions for a cryocooler-cooled cryostat (the pulse tube stage of a dilution refrigerator, without the dilution unit):

1. **Forecasting:** from the first hours of a cooldown, predict when the payload will be cold.
2. **Fault detection:** while the cryostat sits at base temperature, detect a slow fault early.

Everything is in [`Cryostat_RC_ML.ipynb`](Cryostat_RC_ML.ipynb). It runs in under a minute.

> **All data is simulated, and the physics is simplified.** The goal is to understand the structure of these problems, not to claim performance on a real system. See [Assumptions and limitations](#assumptions-and-limitations).

## The model

The model follows the nodal approach in:

> R. C. Dhuley, *Modeling the cooldown of cryocooler conduction-cooled devices*, Fermilab technical memo FERMILAB-TM-2782-TD (2022), [arXiv:2210.13218](https://arxiv.org/abs/2210.13218).

Each part of the system is a node, joined to the others by heat transfer links. Energy conservation at each node gives one first-order ODE. In circuit terms (temperature = voltage, heat flow = current), it is Kirchhoff's current law:

$$C_i(T_i)\,\frac{dT_i}{dt} = \sum_j G_{ij}\,(T_j - T_i) + Q_{in,i} - Q_{cooler,i}(T_i)$$

![circuit](figures/circuit.png)

It is a **time-varying RC circuit** for two reasons:

- **The capacitor shrinks as it cools.** Copper's heat capacity falls from about 385 J/(kg K) at room temperature to almost zero near 4 K (an electron term in $T$ plus a Debye $T^3$ term).
- **The cooler acts as a resistor to a lower voltage, with a current limit:** $Q = \eta\,\min(a\,(T - T_0),\,P_{max})$. So each node's time constant $C(T)/a$ falls from about an hour to under a second during the cooldown.

![cooldown](figures/cooldown.png)

## Question 1: forecasting the cooldown

200 simulated cooldowns with random masses, cooler health, radiation load and copper link quality. Target: the time when the payload drops below 4.5 K (mean 21.5 h, std 2.2 h).

- **Gaussian process:** log temperatures every 30 minutes in the first H hours as inputs, trained on 150 past cooldowns. It gives an uncertainty with each prediction.
- **RC model fit:** fit 3 unknown parameters (two mass scales and cooler health) to the first H hours by least squares, then run the model forward. It needs no past cooldowns. Radiation and link values are left at nominal on purpose, so the model is a bit wrong.

![fit](figures/rc_fit.png)

| Data seen | GP, mean abs error | RC fit, mean abs error |
|---|---|---|
| 2 h | 0.78 h | |
| 4 h | 0.34 h | 0.34 h |
| 6 h | 0.27 h | 0.25 h |
| 10 h | 0.12 h | |

Predicting the average for every run gives 1.75 h. The two methods are similar here. The GP needs a history of past runs; the RC fit needs a reasonable model.

## Question 2: detecting a slow fault

The cryostat sits at base for 6 days. Room temperature has a daily cycle and drift, and the cooler power wobbles slightly (not measured). There are two slow faults, each a small change to the circuit:

- **Leak:** an extra conductance between the shield and the payload, growing over time.
- **Cooler wearing:** the cooler health $\eta$ drops over time.

There are two detectors, both with a threshold set on healthy runs and a 1-hour persistence rule:

- **No model:** watch how far each thermometer moves from its usual value.
- **Model residual:** feed the measured room temperature into the RC model and compare predicted and measured temperatures. The room cycle is explained by the model, so it drops out of the residual.

![detection](figures/fault_detection.png)

| | Leak: delay / warning before failure | Cooler: delay / warning before failure |
|---|---|---|
| No model | 1.3 h / 11.3 h | 4.8 h / 41.3 h |
| Model residual | 1.3 h / 11.5 h | 3.0 h / 43.3 h |

Neither detector raised a false alarm on 10 healthy test runs, and both caught all 30 faults before failure. The model helps only for the cooler fault, because that fault first shows on the shield thermometer, which is also the one the room cycle moves most. A simple rule (is the shield residual or the payload residual larger?) identified the fault type in 30/30 runs.

## Assumptions and limitations

- **Simplified physics:**
  - Three lumped nodes, with one temperature per part.
  - Copper heat capacity and the cooler curves are simple formulas, not NIST data or a manufacturer's load map.
  - Conductances are constant, while real ones change with temperature.
- **Simulated data:** Gaussian noise, simple disturbances, and clean, isolated faults. Real logs have drift, gaps, operator actions and overlapping problems.
- **The residual detector uses the same model that made the data,** apart from the noise and the unmeasured cooler wobble. On a real system the model is wrong in ways that add to the residual, so it would first need calibration on real healthy data.
- **The results depend on the parameter ranges chosen.**

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Cryostat_RC_ML.ipynb
```

## Author

Matin Azadmanesh ([LinkedIn](https://www.linkedin.com/in/matin-azadmanesh))
