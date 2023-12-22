Technologies utilisées:
* Serilog 
  > https://github.com/serilog/serilog/wiki


Packages:
* Serilog
* Serilog.AspNetCore
* Serilog.Expressions
* Serilog.Extensions.Logging
* Serilog.Sinks.Console 

## Utilisation:
### Intégration de Serilog dans le serveur
Program.cs:
```cs
using Serilog;

builder.Host.UseSerilog((ctx, lc) =>
   lc.WriteTo.Console().ReadFrom.Configuration(ctx.Configuration));
```

### Configuration de serilog:
appsettings.json:
```json

  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Information",
        "Microsoft.Hosting.Lifetime": "Information"
      }
    },
    "WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "./logs/log-.txt",
          "rollingInterval": "Day"
        }
      },
      { "Name": "Console" }
    ],
    "Enrich": [ "FromLogContext", "WithThreadId", "WithClassName" ]
  }

```
### Éléments clefs:
```json
"MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Information",
        "Microsoft.Hosting.Lifetime": "Information"
      }
    },
```
Indique le niveau minimum de logging de l'application, les messages d'importance inférieur sont ignoré lors de l'execution.
Override indique des conditions qui ont priorité sur le niveau par défaut, dans le cadre du développement, il est conseillé de garder les overrides au même niveau que le niveau par défaut. Toutefois, lors de la publication d'une itération, garder le niveau des overrides plus élevé est conseillé.

Liste des niveaux de logging selon la documentation de Serilog:
1. Verbose - tracing information and debugging minutiae; generally only switched on in unusual situations
2. Debug - internal control flow and diagnostic state dumps to facilitate pinpointing of recognised problems
3. Information - events of interest or that have relevance to outside observers; the default enabled minimum logging level
4. Warning - indicators of possible issues or service/functionality degradation
5. Error - indicating a failure within the application or connected system
6. Fatal - critical errors causing complete failure of the application

```json
"WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "./logs/log-.txt",
          "rollingInterval": "Day"
        }
      },
      { "Name": "Console" }
    ],
    "Enrich": [ "FromLogContext", "WithThreadId", "WithClassName" ]
  }

```

WriteTo indique l'output de serilog:
```json
       {
        "Name": "File",
        "Args": {
          "path": "./logs/log-.txt",
          "rollingInterval": "Day"
       }
```
Permet a serilog d'enregistrer les logs dans un fichier, cela laisse une trace permanente qui est extrêmement utile dans le maintien de l'application

```json
 { "Name": "Console" }
```
Permet a serilog d'écrire dans la console

```json
 "Enrich": [ "FromLogContext", "WithThreadId", "WithClassName" ]
```
Les enrichisseurs déterminent quelles informations seront inscrites dans les logs
Il est facile d'en ajouter ou d'en retirer, en ajouter trop rend la consultation difficile dû à une surcharge d'information.
D'autres enrichisseurs peuvent être trouvé dans la documentation de serilog

### Syntaxe de logging
exemple tiré de STIMULUS_V2.Server.Controllers.ComposantController
```cs
[HttpPost("Create")]
        public async Task<IActionResult> Create([FromBody] Composant composant)
        {
            var response = await composantService.Create(composant);
            var log = Log.ForContext<ComposantController>();
            var apiResponse = StatusCode(response.StatusCode, response);
            log.Information($"Create([FromBody] Composant composant = {composant}) \n  Response: {apiResponse}");
            return apiResponse;
        }
```
`var log = Log.ForContext<ComposantController>();`
Initialise le logger, le context doit être dans les enrichisseurs dans la configuration (appsettings.json) pour apparaitre dans les logs
`log.Information($"Create([FromBody] Composant composant = {composant}) \n  Response: {apiResponse}");`
Message qui sera affiché dans les logs
`log.Information`
Information peut-être substitué par n'importe quel autre niveau de logging, si le niveau indiqué est inférieur au minimum, le message n'apparaîtra pas dans les logs. Les messages contenant de l'information de faible importance peuvent donc être mis plus bas, alors que des messages importants tel que des erreurs critiques peuvent recevoir un niveau plus élevé.


