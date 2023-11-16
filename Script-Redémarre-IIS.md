# Pourquoi ?

Suite à des crash répété de l'App pool IIS, une problématique à été rencontrer. Il faut à chaque fois redémarré l'app pool à la main et une seule personne y a accès, il a été donc décider de créer un script qui surveille l'app pool tous les 10 secondes et si cette dernière crash

# Comment faire le script ?

Créé votre script qui surveillera le crash de l’API, 

Le code d’erreur problématique c’est le 503 
 
```powershell
Import-Module WebAdministration

# Définir le nom de l'app pool à surveiller
$AppPoolName = "nom-app-pool"

function CheckAndRestartAppPool{
        try{
        # First we create the request'.
        $HTTP_Request = [System.Net.WebRequest]::Create('https://nom_site_web/')

        # We then get a response from the site.
        $HTTP_Response = $HTTP_Request.GetResponse()

        # We then get the HTTP code as an integer.
        $HTTP_Status = [int]$HTTP_Response.StatusCode

        if ($HTTP_Status -eq 200) {
            Write-Host "Site is OK!"
        }
        #elseif ($HTTP_Status -eq 503) {
        #    Write-Host "API DOWn"
        #}
    }
    catch{
        if ($_ -like "*503*") { 
          Restart-WebAppPool -Name $AppPoolName
          Write-Host "Application Restarted"
        }
        #Write-Host $_
    }
}

$nb = 0

while ($nb -ne 29){
    
    Start-Sleep -Seconds 10

    CheckAndRestartAppPool

    $nb = $nb + 1
}
```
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
