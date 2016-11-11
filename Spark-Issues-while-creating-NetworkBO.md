1. Job Failed due to ***Connection to bdpd-vm02-8.uhc.com/10.204.23.122:45558 has been quiet for 120000 ms while there are outstanding requests. Assuming connection is dead; please adjust "spark.network.timeout" if this is wrong.***

    1. Resolution: 
       1. persist  Large dataset which is union of three datasets.
       2. increase spark.network.timeout - which might not be required
