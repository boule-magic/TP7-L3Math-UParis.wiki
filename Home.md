* Setup : 
```
sudo apt install libgtk-3-dev
git clone https://github.com/boule-magic/TP7-L3Math-UParis
cd TP7-L3Math-UParis
chmod +x compile
chmod +x compile_exemple
```
* Compiler programme.c : 
```
./compile
```
* Compiler exemple.c : 
```
./compile_exemple
```
# Projet-L3Math-UParis
* writergba (convertir des .jpg en .png) : 

***
 Le rendre exécutable :
```
sudo apt install valgrind
git clone https://github.com/boule-magic/TP8-L3Math-UParis
cd TP8-L3Math-UParis
```
* Compilation (valgrind) : 
```
gcc -Wall -g programme.c
```
* Exécution (valgrind) : 
```
valgrind ./a.out
```