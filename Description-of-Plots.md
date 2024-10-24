Plots that are created when using the provided description here:

Fano-Factor:

![ControlTest_fanofactor_CHEM](https://github.com/user-attachments/assets/49311626-c726-4ac5-ab6a-31ad6e4c9b2e)

* Var(N_t)/E(N_t), N_t= number of spikes in time interval t
* The Fano factor provides a method to describe the variability in spiking activity and to relate it to the variability associated with a Poisson process.
* If FF->1 for t->0, then we are dealing with a poisson process, i.e the spikes are random

Poincare:

![ControlTest_poincare_CHEM](https://github.com/user-attachments/assets/911d8377-764b-4281-925d-61fb83792e6a)

* Relates inter-spike intervals (ISIs) to one another
* Always plots (ISI_n, ISI_n+1)
* This means that if points lie close to the line x=y, the next ISI is similar to the previous one

Spikelets:

![ControlTest_spikelets_CHEM](https://github.com/user-attachments/assets/dceebf6e-369c-4a46-bf40-665795ef6a63)

* shows spike regularity in comparison to spike length

It is also possible to create these plots with the code:

Metric Comparison:

* different parameters are compared over multiple files
* 480/(Number of Spikes -1); Fano Factor; Frequency Maximum, ISI Difference, ISI Maximum, ISI Mean, ISI Median, ISI Minimum, ISI Skewtest, ISI Standard, ISI Variance, Number of Spikes, RMSSD

Relevant Spikes:

![C_GO_04_relevant_spikes](https://github.com/user-attachments/assets/61bee352-21d3-4292-9802-a024f761b043)

Sanitized Data:

![C_GO_04_sanitized_data](https://github.com/user-attachments/assets/e6fc6007-8804-4ffc-91a9-7c30e52551a4)

Sauer:

![C_GO_04_sauer2](https://github.com/user-attachments/assets/18b6188c-3dd7-4eb0-b331-be3b7a86fea3)



