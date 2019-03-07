Here are the steps I had gone through to get access to my value in the key vault.

### Step 1: Make sure your app is able to connect. Platform Settings/Identity/*Turn on*
(Allows Azure resources to authenticate to cloud services (e.g. Azure Key Vault) without storing credentials in code)

<img width="1200" alt="step1" src="https://user-images.githubusercontent.com/25112069/53986740-de197c00-40d3-11e9-84a1-6ed75a258db1.png">

<img width="1200" alt="step2" src="https://user-images.githubusercontent.com/25112069/53986803-0012fe80-40d4-11e9-8c0e-a8646967ef48.png">

### Step 2: Move to the key vault you want want to access (eg. the group key vault). Navigate to Access Policies

<img width="261" alt="step3" src="https://user-images.githubusercontent.com/25112069/53987085-d1495800-40d4-11e9-8144-67b2d9b075f9.png">

### Step 3: Click "Add New +" ... Then search function name.
<img width="1200" alt="screen shot 2019-03-07 at 12 33 03 pm" src="https://user-images.githubusercontent.com/25112069/53987264-5b91bc00-40d5-11e9-9e54-c25eef58bac7.png">


### Step 4: `local.settings.json`
<img width="810" alt="screen shot 2019-03-07 at 12 41 14 pm" src="https://user-images.githubusercontent.com/25112069/53987602-541ee280-40d6-11e9-89c7-3b1fdee1fa8d.png">

### Step 5: This is the code in visual studio to grab the values from my `local.settings.json` file to use them in my application. This is so I can push to Github w/o my keys online.

<img width="833" alt="screen shot 2019-03-07 at 12 42 44 pm" src="https://user-images.githubusercontent.com/25112069/53987774-cdb6d080-40d6-11e9-94ee-7bd8c6065408.png">

<img width="1310" alt="screen shot 2019-03-07 at 12 43 07 pm" src="https://user-images.githubusercontent.com/25112069/53987779-d0192a80-40d6-11e9-8d38-9999a03bd540.png">

<img width="1104" alt="screen shot 2019-03-07 at 12 43 20 pm" src="https://user-images.githubusercontent.com/25112069/53987780-d0192a80-40d6-11e9-97ca-4cc46326cadd.png">

## By this time the app should be able to grab the keys from your settings and connect locally to the Azure key vault. 

### Last step: Match your `local.settings.json` keys and values in you function settings, so when your app in live, it knows where to grab the values. 
<img width="984" alt="screen shot 2019-03-07 at 12 46 51 pm" src="https://user-images.githubusercontent.com/25112069/53988057-72391280-40d7-11e9-8818-7ed2225fa860.png">


