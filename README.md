# EdgeFPGA-NearMiss
EdgeFPGA_NearMiss_SignalPriority_R1
Run order (Python 3, scikit-learn, numpy, matplotlib; Node.js with the docx package):
  python3 nearmiss_sim.py   # episodes, perception model, classifiers, fixed-point study -> out/results_A_B.json
  python3 signal_sim.py     # closed-loop intersection simulation -> out/results_C.json
  python3 figures.py        # 300 DPI figures -> out/fig/
  node build_paper.js       # manuscript .docx, all numbers read from the JSON results
Seeds are fixed, so reruns reproduce the reported values.

