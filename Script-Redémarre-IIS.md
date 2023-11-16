# Comment faire une task qui surveille le crash d’API

Créé votre script qui surveillera le crash de l’API, 

Le code d’erreur problématique c’est le 503 

## Le script 

    Import-Module WebAdministration

    # Définir le nom de l'app pool à surveiller
    $AppPoolName = "p22e1api-dev.dicjprojet"

    function CheckAndRestartAppPool{
        try{
            # Requête qui test la réponse de l'application Web
            $HTTP_Request = [System.Net.WebRequest]::Create('https://p22e1api-dev-dicjprojet.cegepjonquiere.ca/api/Etudiants')

            # Récupère la réponse du site
            $HTTP_Response = $HTTP_Request.GetResponse()

            # Transfert la réponse en integrer
            $HTTP_Status = [int]$HTTP_Response.StatusCode

            #Si le code retourné est 200 le site est OK
            if ($HTTP_Status -eq 200) {
                Write-Host "Site is OK!"
            }
        }
        # Récupère l'erreur si la création de requête n'a pas fonctionné
        catch{
            # Cherche dans la chaine de caractère si il y a l'erreur 503 si oui il redémarre l'app pool
            if ($_ -like "*503*") { 
              # Redémarre l'app pool
              Restart-WebAppPool -Name $AppPoolName
              Write-Host "Application Restarted"
            }
            #Write-Host $_
        }
    }

    # Appel la fonction
    CheckAndRestartAppPool

# Comment créer la Task

1. Accéder au **Task Scheduler** sur votre serveur (DICJWIN01)
2. Dans le menu à droite appuyez sur _Create Task_ 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/46a635f7-dc61-4b9a-a6ec-bc789550b752)

3. Mettre un titre Indicatif
4. Dans l'onglet **General** avoir ces options de cochés 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/89f5f19c-d428-4331-aaea-0df7275d1a31)

5. Dans l'onglet **Trigger**, créer un trigger avec ces options 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/4235594a-cd16-476d-8d75-ba961d19959f)

6. Dans l'onglet **Actions**, créer un Action 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/42ddf8ce-e5a1-417e-af53-678e7c2710d5)

**Program/scripts :** powershell

**Add arguments (optional) :** -ExecutionPolicy Bypass -File "C:\MyUser\Script.ps1"

7. Conditions 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/7bf7205d-1674-443d-9ee7-420f118b9e3a)

8.  Settings 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/13a1b4a2-0ed9-400e-9c1f-2c047c30b9e6)

Voila maintenant vous avez un script qui redémarre votre App pool tous les 5 minutes


