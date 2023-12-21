# Voici le fichier de Publication

Pour publier l'application Stimulus_V2 vous devez publier la solution **SERVER !**

Voici à quoi votre fichier de publication (.PublishSettings) doit ressembler :

```xml
<?xml version="1.0" encoding="utf-8"?>
<publishData>
  <publishProfile
    publishUrl="https://DICJWIN01:8172/msdeploy.axd"
    msdeploySite="stimulus-dev-dicjprojet"
    destinationAppUrl="https://stimulus-dev-dicjprojet.cegepjonquiere.ca:443/"
    mySQLDBConnectionString=""
    SQLServerDBConnectionString=""
    profileName="Default Settings"
    publishMethod="MSDeploy"
    userName="CEGEPJONQUIERE\2132535"/>
</publishData>
```
**publishUrl**: Lien du serveur, dans l'exemple c'est DICJWIN01 ;

**msdeploySite** : C'est l'App Pool IIS ;

**destinationAppUrl**: C'est l'URL du site

**userName** : Nom du compte qui doit publié, dans l'exemple c'est le compte de l'élève 2132535

# Problèmes possibles 

Lors de la publication vous pouvez rencontrer plusieurs problème, voici les problèmes les plus majeures que nous avons pu avoir 

## Publish ne fonctionne pas, car dossier doubler

Quand je veux publish le FrontEnd il y a un erreur de chemin relatif en doublons : 

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/b3b89eb0-2d93-4802-b2b6-bd753f144e95)

Juste mettre dans le *.csproj cette ligne :  

```c#
<ErrorOnDuplicatePublishOutputFiles>false</ErrorOnDuplicatePublishOutputFiles>
```

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/e567c635-52c5-4dbe-8387-08b7ebd7a298)

![image](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89463262/e917d6ec-0dca-43a4-a609-2f3fe1882a3f)

## Non détection des fichiers json

Si vous voulez mettre des mots de passes ou bien des ligne de connexion vous les mettez généralement dans un fichier nommé appsetting.json ou bien appsetting.development.json, mais il est possible que votre builder ne peux pas les voir lors du build de la publication ou bien du build dotnet. 

Il faut donc, mettre ces lignes qui initialisent ses fichiers dans le builder du projet qui se trouve généralement dans le Program.cs ou bien Setuo.cs 

```c#
var builder = WebApplication.CreateBuilder(args);

// Configuration des fichiers de configuration
builder.Host.ConfigureAppConfiguration((hostingContext, config) =>
{
    var env = hostingContext.HostingEnvironment;

    config
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
        .AddJsonFile($"appsettings.Development.json", optional: true)
        .AddEnvironmentVariables();
});

var app = builder.Build();

app.Run();
```

Voici les lignes qui initialise les json : 
```c# 
// Configuration des fichiers de configuration
builder.Host.ConfigureAppConfiguration((hostingContext, config) =>
{
    var env = hostingContext.HostingEnvironment;

    config
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
        .AddJsonFile($"appsettings.Development.json", optional: true)
        .AddEnvironmentVariables();
});
```
Les autres lignes sont les lignes qui construit et build l'application normalement.