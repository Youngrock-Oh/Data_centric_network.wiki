## Codes for network simulation
 - Network_Simulation.py: Run simulation
 - Network_Classes.py: Classes for the simulation
 - Analytic_res.py: Functions for analytic approaches
  1. delay_return(locations_source, locations_server): return delay matrix for given locations of nodes, 
   analytic_avg_delay_two_layers(arrival_rates, service_rates, delta, A): return avg service completion time for two layers
  
- KJ.py: grad_projected(arrival_rates, service_rates, delta, initial_a): written by KJ, gradient with projection

- JS.py: barrier_method(arrival_rates, service_rates, delta, initial_a, eps1 = 1e-7, eps2 = 1e-7, t0 = 1, m = 1.1, alpha = 0.01, beta = 0.1): writeen by JS

## Achievement list

1. Network simulation
  - Multiple layers (confirmed), volume decrease (confirmed), data type (not confirmed yet)
2. Analytic evaluation
  - Multiple layers (confirmed), volume decrease (confirmed)
  * Should include data type
3. Optimization of the routing probabilities
  - Barrier method for two layers (confirmed)
  - Projected gradient method (on working)