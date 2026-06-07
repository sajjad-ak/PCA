====================================================================
 CE 342 - Computational Methods and Techniques (Spring 2026)
 Course End Project (CEP)
 GIK Institute of Engineering Sciences & Technology

 Topic      : Stock Market Analysis Using Numerical Methods
 Reg. Nos.  : [ending in] 609 and 634
 Instructor : Dr. Muhammad Omer Bin Saeed
====================================================================

--- HOW TO RUN ---

1. Open MATLAB
2. Set the Current Folder to this directory (StockMarket_CEP/)
3. Type in the Command Window:
       >> main
4. All 8 parts run automatically.
5. Plots are saved in the 'plots/' subfolder.

--- FILE STRUCTURE ---

StockMarket_CEP/
│
├── main.m                          ← START HERE (runs everything)
│
├── part1_floating_point_errors.m   ← Part 1: Float Errors in Returns
├── part2_root_finding.m            ← Part 2: Bisection, NR, Secant
├── part3_interpolation.m           ← Part 3: Lagrange & Cubic Spline
├── part4_curve_fitting.m           ← Part 4: Least Squares (Lin/Poly)
├── part5_differentiation_integration.m ← Part 5: Diff & Integration
├── part6_linear_systems.m          ← Part 6: Gauss Elim, LU Decomp
├── part7_eigenvalue_svd.m          ← Part 7: Power Iteration, PCA, SVD
├── part8_ode_stock_model.m         ← Part 8: Euler, RK4, GBM
│
├── plots/                          ← Auto-generated plots folder
│   ├── part1_floating_point.png
│   ├── part2_root_finding.png
│   ├── part3_interpolation.png
│   ├── part4_curve_fitting.png
│   ├── part5_diff_integ.png
│   ├── part6_linear_systems.png
│   ├── part7_eigenvalue_svd.png
│   └── part8_ode_stock_model.png
│
└── README.txt                      ← This file

--- TOPICS COVERED (mapped to CE 342 Syllabus) ---

Part | CE 342 Topic                   | Stock Market Application
-----|-------------------------------|-----------------------------
 1   | Floating-point errors          | Error in daily return computation
 2   | Root-finding (Bisect/NR/Sec)   | Break-even price (NPV = 0)
 3   | Interpolation (Lagrange/Spline)| Estimate prices on missing days
 4   | Curve Fitting (Least Squares)  | Trend line & price forecasting
 5   | Numerical Diff & Integration   | Momentum, turning points, total return
 6   | Linear Systems (Gauss/LU)      | Portfolio weight optimization
 7   | Eigenvalues, SVD               | PCA on multi-stock portfolio
 8   | ODEs (Euler, RK4)              | Geometric Brownian Motion model

--- NOTES ---
- All data is synthetically generated (no internet required).
- To use real data: load a CSV using readtable() and replace
  the 'prices' and 'days' variables in main.m.
- MATLAB R2019b or later recommended.
====================================================================
