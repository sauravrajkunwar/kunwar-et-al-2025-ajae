Correspondence to: Saurav Raj Kunwar (skunwar2@illinois.com or sauravkunwar4@gmail.com)
336 Mumford Hall, University of Illinois at Urbana-Champaign, 1301 W. Gregory Dr., Urbana, IL 61801.


Variables Notations as used in the code:

Y = Revenue ($)
S = Carbon sequestration (tCO2 eq.)
E = GHG emissions (tCO2 eq.)
N = Nitrogen (lbs.)
X1 = Land (acres)
X2 = Corn seed cost ($)
X3 = Phosphorus (lbs.)
X4 = Potassium (lbs.)
X5 = Pesticide cost ($)
X6 = Organic matter (%)
O = Minimum land area (solution from Equation 22 or 23)

* Note that the solution from Equation 22 (23) is equal to the solution from Equation 20 (21)

The GAMS codes are provided as text files and are
1. GAMS_code_1: for carbon sequestration technology fields
2. GAMS_code_2: for GHG emissions technology fields

Notice that these codes need to be run separately for different field types: cover-crop and non-cover-crop fields


Instructions on using the GAMS code

******* GAMS_code_1 *************

1. Produce results for carbon sequestration technology fields.
2. First, run only the model DUAL_Y_VRTS1. Model DUAL_Y_VRTS2 is commented out.
3. Get results from the model DUAL_Y_VRTS1: efficiency scores.
4. Save the solution as O and combine it with the original data in Excel.
5. Rerun only the model DUAL_Y_VRTS2, commenting out DUAL_Y_VRTS1.
6. Get results: shadow prices

******* GAMS_code_2 *************

1. Produce results for GHG emissions technology fields.
2. First, run only the model DUAL_E_VRTS1. Model DUAL_E_VRTS2 is commented out.
3. Get results from the model DUAL_E_VRTS1: efficiency scores.
4. Save the solution as O and combine it with the original data in Excel.
5. Rerun only the model DUAL_E_VRTS2, commenting out DUAL_E_VRTS1.
6. Get results: shadow prices