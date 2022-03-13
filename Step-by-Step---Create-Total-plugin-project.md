This is a Step by Step guide to creating a TOTAL plugin.

### Create your new project
In Delphi, go to File --> New --> DLL

![image](https://user-images.githubusercontent.com/76655220/158079686-228d8ead-a9bc-4f9d-8927-a2234b0eb5f0.png)
 
Save your project.  
Add a new unit to the project and save.

## Configure Project Options
### Compiler
Open project options and go to Delphi Compiler. 
1. Change target to "All Configurations - WIN 32bit"
2. Add a conditional Define for EXPERT.  
![image](https://user-images.githubusercontent.com/76655220/158080216-1c4067ca-6ed6-4ee1-85b2-8245c6a9f659.png)

3. Add TOTAL and Kastri to Search Path.  
![image](https://user-images.githubusercontent.com/76655220/158080246-1f99e212-be35-4d57-82bb-6f07a45f4b4b.png)  
### Runtime Packages
Go to Packages, Runtime Packages.
1. Change target to "All Configurations - Win 32Bit"
2. Link with Runtime Packages = true
3. Runtime Packages  add these ` designide;vclx;vcl;vclimg;rtl ` .  
![image](https://user-images.githubusercontent.com/76655220/158081159-d9eecf28-8b1e-4e48-8022-309baf6147be.png)

### Debugger
1. Change target to "All Configurations - Win 32Bit"
2. Host application = `C:\Program Files (x86)\Embarcadero\Studio\22.0\bin\bds.exe` .  
3. Parameters = `-np -r SEIEDev`.  
* np disables welcome screen  
* -r creates a seperate profile to debug in.  
![image](https://user-images.githubusercontent.com/76655220/158082907-8d2980e6-db95-4a03-8282-ab7e405351cd.png)

## Create Resources
Create a subfolder in your project called Resources
copy in your icon 
copy in Icon.rc from this project and edit with your icon name

## Edit DPR file
Add Include and Resoure directives after library
`{$R 'Icon.res' 'Resources\Icon.rc'}  
{$I DW.LibSuffixIDE.inc}`  
![image](https://user-images.githubusercontent.com/76655220/158083006-683d9a70-9a2b-49d8-a256-b7f60631062d.png)

# Add Code to your Unit 
 Setup is now complete, just add code to your unit file





