# Laborator 8 – Programare probabilistă cu PyMC

## Model
- Prior: n ~ Poisson(10)
- Verosimilitate: Y | n, θ ~ Binomial(n, θ), cu θ cunoscut
- Se calculează posteriorul lui n pentru Y ∈ {0, 5, 10} și θ ∈ {0.2, 0.5}
  (vizualizare cu `az.plot_posterior`, într-o singură fereastră).

## Efectul lui Y și θ asupra posteriorului
Analitic, n − Y | Y ~ Poisson(10·(1 − θ)), deci E[n | Y] = Y + 10(1 − θ).

| Y  | θ=0.2 (media ≈) | θ=0.5 (media ≈) |
|----|-----------------|-----------------|
| 0  | 8               | 5               |
| 5  | 13              | 10              |
| 10 | 18              | 15              |

**Efectul lui Y:**
- Y crește => posteriorul se deplasează spre dreapta, deoarece n ≥ Y
  (clienții care au cumpărat au intrat cu siguranță în magazin).
- Pentru Y = 10, valorile n < 10 au probabilitate 0.
- Dispersia rămâne aceeași la același θ, deoarece Var(n | Y) = 10(1 − θ).

**Efectul lui θ:**
- θ mic (0.2): cumpără puțini clienți, deci un Y dat spune puțin despre n.
  Mulți clienți au intrat fără să cumpere, așa că posteriorul este
  deplasat mai mult spre dreapta (n ≈ Y + 8) și mai larg.
- θ mare (0.5): Y este mai informativ despre n.
  Posteriorul este mai aproape de Y (n ≈ Y + 5) și mai îngust.

**Comparație cu priorul:**
- Pentru Y = 0 și θ = 0.5, posteriorul este deplasat sub prior
  (media 5 față de 10), pentru că nicio cumpărare sugerează mai puțini vizitatori.
- Pentru Y = 10 și θ = 0.2, media posterioară (18) depășește media priorului (10).
  Observația indică un număr mare de vizitatori, deoarece cumpără doar 20% dintre ei.