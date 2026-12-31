# Optimization problems in Pyomo: study notebooks

Nine worked problems in production planning, scheduling, energy, finance and facility location, solved in Python with [Pyomo](https://www.pyomo.org/).

**These are study notebooks.** The problems and most of the code come from the notebooks for *Hands-On Mathematical Optimization with Python* by Krzysztof Postek, Alessandro Zocca, Joaquim Gromicho and Jeffrey Kantor. I worked through them in May 2024. If you want to learn this material, start with [the authors' own version](https://mobook.github.io/MO-book/).

For my own research, see [my papers](https://dare-badejo-001.github.io/research/).

<img src="images/facility-location.png" width="49%" alt="Two hundred customers on a map, each joined to one of the facilities the model chose to open."> <img src="images/power-network.png" width="49%" alt="A power network drawn as circles joined by lines, with the generators in color.">

*Left: which sites to open for 200 customers. Right: the power network used in the dispatch problem. Both are saved results from the notebooks.*

## Notebooks

| Notebook | The question | Original |
|---|---|---|
| [Production planning](BIM_Production_planning_using_linear_optimization.ipynb) | How many of each microchip should a factory make? | [2.1](https://mobook.github.io/MO-book/notebooks/02/01-bim.html) |
| [Least absolute deviation regression](Least_absolute_Deviation%28LAD%29_Regressions.ipynb) | How do you fit a line using absolute errors? | [2.2](https://mobook.github.io/MO-book/notebooks/02/02-lad-regression.html) |
| [Portfolio choice](MAD_Porfolio_Optimization.ipynb) | Which mix of shares gives a target return with the least variation? | [2.3](https://mobook.github.io/MO-book/notebooks/02/03-mad-portfolio-optimization.html) |
| [Worst-case production planning](BIM_WorseCase.ipynb) | What if you don't know the selling prices? | [2.4](https://mobook.github.io/MO-book/notebooks/02/04-bim-maxmin.html) |
| [Worst case against average case](multi_facility_problem.ipynb) | What does it cost to play safe? | [2.9](https://mobook.github.io/MO-book/notebooks/02/09-production-facility-worst-case.html) |
| [Electric vehicle charging](Recharging_Strategy_For_EV_Cars.ipynb) | Where should you stop to charge on a long drive? | [3.3](https://mobook.github.io/MO-book/notebooks/03/03-recharging-electric-vehicle.html) |
| [Machine scheduling](Machine_scheduling.ipynb) | In what order should one machine do seven jobs? | [3.5](https://mobook.github.io/MO-book/notebooks/03/05-machine-scheduling.html) |
| [Facility location](facility_location_problem.ipynb) | Which sites should you open, and who should they serve? | [3.6](https://mobook.github.io/MO-book/notebooks/03/06-facility-location.html) |
| [Power dispatch](Energy_dispatch_problem.ipynb) | Which power plants should run, and how hard? | [4.6](https://mobook.github.io/MO-book/notebooks/04/06-power-network.html) |

## One result worth seeing

In the machine scheduling notebook, seven jobs share one machine and each has a due date. This is the total time past due for each way of ordering them:

| Rule | Total past due |
|---|---|
| In the order listed | 68 |
| Shortest job first | 51 |
| First in, first out | 31 |
| Earliest due date | 27 |
| Optimized | 16 |

## Planning the charging stops

The electric vehicle notebook plans a 2,000 km drive. The lower chart is the battery level: it falls as the car drives and jumps at each charging stop.

<img src="images/ev-charging.png" width="100%" alt="Top: charging stations along the route and their charging rates. Bottom: battery level over the drive, staying between the lower and upper limits.">

## Running them

Each notebook has an "Open in Colab" button and installs what it needs. Most use the free HiGHS solver, and facility location uses CBC.

**Known problem:** the saved run of the portfolio notebook stops with solver errors, so its later results are missing.

## Credit and license

The original notebooks are copyright (c) 2022 Jeffrey Kantor and shared under the MIT License, which is included in [LICENSE](LICENSE).

> Postek, K., Zocca, A., Gromicho, J. A. S. and Kantor, J. C. (2025). *Hands-On Mathematical Optimization with Python*. Cambridge University Press. https://doi.org/10.1017/9781009493512
