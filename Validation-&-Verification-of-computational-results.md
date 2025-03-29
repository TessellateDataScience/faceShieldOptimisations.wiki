Our research relies on a _computational fluid dynamics_ methodology. As such, we've conducted some investigations focussing on the reliability of this computational approach to generate results that are relatively accurate and precise. We've tried to establish greater confidence that our results are relatively insensitive to numerical parameters (verification) and also somewhat represent the 'real-world' physical airflow (validation).

## Verification
We investigated the effect of changing numerical (internal) parameters on the resultant computational results. We primarily measured the number of bioaerosols inhaled by the person listening (quantitative metric). Generally we maintained moderate precision of inhaled values for lower computational cost by selecting convergence tolerance (i.e. _residuals_) values that were a combination of tighter (for standard solvers) & relaxed (for PIMPLE-based solver). Specifically, the table below shows the inhaled bioaerosols for differing residual values, with the middle column showing the metric value when varying the PIMPLE-based residuals, while the right column shows the metric while varying the standard solvers residuals. 

| Residual value | Bioaerosols (PIMPLE-based) | Bioaerosols (standard-based) |
| --------  | ------------------- |-----------------------|
| None      | 	     1465         | -                     |
| 1e-1      |	     1420         | -                     |
| 1e-2      |	     1478         | -                     |
| 1e-3      |	     1444         | 1453                  |
| 1e-4      |	     1459         | 1465                  |
| 1e-5      | -                   | 1588                  |
| 1e-6      | -                   | 1521                  |
| 1e-7      | -                   | 1596                  |
| 1e-8      | -                   | 1621                  |
| 1e-9      | -                   | 1423                  |

## Validation
Our computation results gave insight into the airflow exiting the mouth and further down-stream. The bioaerosols’ trajectory appeared somewhat consistent with some limited speech 'clouds' captured in physical experiments for particular values of our custom boundary condition. 

Generally we approached a more realistic cloud volume using a lower value of _axial velocity_, shown in the left column (which is consistent with the actual values measured in physical experiments) in combination with a moderate value of _fluctuation scale_, shown in the right column. However such real-world data is in very short-supply, thus a stronger dataset is required for more rigorous validation of our computational modelling (especially for our longer speaking times that includes more complex speech than basic elements such as syllables). We are in the process of creating this real-world dataset.

<div align="right">fS = 1.25</div>
<img src="https://github.com/user-attachments/assets/5a047804-28eb-4bb9-bcf9-6621a4249b48" width=50% height=50%><img src="https://github.com/user-attachments/assets/2259b79f-5ffb-4187-a7fc-69b989966bb3" width=50% height=50%>
<div align="left">aV = 0.5 m/s</div>  

<div align="right">fS = 1.50</div> 
<img src="https://github.com/user-attachments/assets/028f83b0-fa54-4972-a6d9-1bc596c6de32" width=50% height=50%><img src="https://github.com/user-attachments/assets/3fda1ed3-e2ab-4d38-8162-1951fb9a82c2" width=50% height=50%>  
<div align="left">aV = 1.0 m/s</div>  

<div align="right">fS = 1.75</div> 
<img src="https://github.com/user-attachments/assets/3e53c331-4501-4016-b375-9a22a50d693e" width=50% height=50%><img src="https://github.com/user-attachments/assets/ca573ae1-5407-4ea8-a288-87558b453b7d" width=50% height=50%>  
<div align="left">aV = 1.5 m/s</div>  