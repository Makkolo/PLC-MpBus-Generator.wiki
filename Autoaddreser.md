## Addressing specific VAV
1. Open the auto addresser program ("PRG_360_VAV_Adressering" by default)
2. Set xReset to true
3. Set xRun to true
4. Open the VAV GVL
5. Set the specific VAV's xAdress variable to true.
6. Check the status variable after addressing is done
7. Open the auto addresser program and set xRun to false.

## Addressing MP-bus line
1. Open the auto addresser program ("PRG_360_VAV_Adressering" by default)
2. Set xReset to true
3. Set the iLinje variable to the line number you want to address
4. Set the iVAV variable to the first VAV to be adressed
5. When its done, go to the GVL and check each VAV's status