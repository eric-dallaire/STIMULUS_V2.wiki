# Publish ne fonctionne pas, car dossier doubler

Quand je veux publish le FrontEnd il y a un erreur de chemin relatif en doublons : 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/b3b89eb0-2d93-4802-b2b6-bd753f144e95)

Juste mettre dans le *.csproj cette ligne :  

```c#
<ErrorOnDuplicatePublishOutputFiles>false</ErrorOnDuplicatePublishOutputFiles>
```

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/e567c635-52c5-4dbe-8387-08b7ebd7a298)

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/e917d6ec-0dca-43a4-a609-2f3fe1882a3f)
