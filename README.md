# BandRefNet

Data for **BandRefNet: Frequency-Band-Specific Variable Selection for Multivariate Time Series Forecasting**.

These machine-readable tables reproduce the values reported in the revised manuscript. The files contain aggregate results rounded to three decimal places. They do not include individual training runs or the original benchmark observations.

| File | Contents |
| --- | --- |
| [Table 1](Table1_Model_features.csv) | Architectural features of BandRefNet and four baselines |
| [Table 2](Table2_Main_results.csv) | Test errors on four datasets at 96, 192, 336 and 720 steps, with the reported averages |
| [Table 3](Table3_Ablations.csv) | Ablations and controls on Electricity and Traffic at 96 steps, including the variant without variable-wise forecast fusion (w/o-PredFusion) |
| [Table 4](Table4_Reference_count.csv) | Sensitivity to the maximum number of reference variables per band and scale at 96 steps |

MSE is mean squared error. MAE is mean absolute error. Smaller values indicate more accurate forecasts. The Avg rows in Table 2 are transcribed directly from the manuscript. Rounding the individual entries before averaging can change the last digit.

The processed benchmark datasets are available from [Time-Series-Library](https://huggingface.co/datasets/thuml/Time-Series-Library/tree/2b66e59ee19dac8f6f19fb5d4997f289fdfea357). The [earlier tables](https://github.com/Qwenyu/BandRefNet/tree/48cf9235192bb3d06ae8e7d055561a406dcb06ef) remain available for the previous model version.
