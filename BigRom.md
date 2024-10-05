## **Schematic:**
![](https://github.com/dinoflorenzi/PC128-OLIVETTI-PRODEST-BIGROM/blob/main/MULTI%20PAGE%20VERSION/Schematic.jpg)
## **Working Logic**
L'SST39SF040(U1) è un flash CMOS multiuso da 4 MBit (MPF) prodotto con la tecnologia CMOS SuperFlash proprietaria SST ad alte prestazioni. L'SST39SF040 scrive (Programma o Cancella) con un'alimentazione da 4,5-5,5 V, ha un bus dati a 8 bit e un bus indirizzi a 19 bit. La porta della cartuccia PC128 ha un bus dati a 8 bit e un bus indirizzi a 14 bit collegati direttamente ai bus flash. Per pilotare i 5 bit di indirizzo alto della flash e commutare tra 32 pagine, la scheda utilizza un IC 74ls373(U2), scrivendo da 0xffe0 a 0xffff (spazio rom di sistema).

