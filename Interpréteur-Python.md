# Interpréteur Python
Technologies utilisées:  
StimulusAPI:  
* SSHNET ([GitHub](https://github.com/sshnet/SSH.NET)) ([NuGet](https://www.nuget.org/packages/SSH.NET/2023.0.0?_src=template))
* Serveur Linux (Ip: 10.10.10.100 ; Nom d'utilisateur: tech ; Mot de passe: jambon1723! ; Moyen de connexion : SSH) 
StimulusFrontEnd:  
* Pas de nouvelles technologies

Méthode d'utilisation:
* Inclure le package Renci.SshNet

Exemples d'utilisation:
* Connexion SSH:
```cs
using (SshClient client = new SshClient(host, username, password))
{
    client.Connect();
    client.RunCommand("commande");
    client.Disconnect();
}

```

* Transmettre des fichier via SCP
```cs
using (var scp = new ScpClient(host, username, password))
{
    scp.Connect();
    using (var fileStream = new FileStream("file/to/upload", FileMode.Open))
    {
        scp.Upload(fileStream, "path/to/remote/file");
    }

    using (var fileStream = System.IO.File.Create("path/to/local/folder"))
    {
        scp.Download("file/to/download", fileStream);
    }
    scp.Disconnect();
}
```

* Envoi de fichier intégré dans une connexion ssh
```cs
using (SshClient client = new SshClient(host, username, password))
{
    client.Connect();
    client.RunCommand("commande");
    using (var scp = new ScpClient(client.ConnectionInfo))
    {
        scp.Connect();
        using (var fileStream = new FileStream("path/to/file", FileMode.Open))
        {
            scp.Upload(fileStream, "path/to/remote/file");
        }
        scp.Disconnect();
    }
    client.RunCommand("commande");
    client.Disconnect();
}
```

* Contenu du serveur Linux:
Le serveur Linux contient les fichiers suivants:
```
├── base
│   ├── container.sh
│   ├── Dockerfile
│   ├── start.sh
```
Contenu des fichiers:
* container.sh : 
```sh
#!/bin/bash
container_name=$1
docker build -t interpreteur .
docker run --name "$container_name" interpreteur > output"_$container_name".txt 2>$1
```
* Dockerfile :
```sh
FROM python:latest
WORKDIR /app
COPY main.py /app/
CMD ["python", "main.py"]
```
* start.sh :
```
container_name=$1
timeout 3 ./container.sh "$container_name"
docker rm -f "$container_name"
```

Exemple d'utilisation:
```sh
./start.sh NomConteneur
```
**Il faut *impérativement* un NomConteneur dans la commande**

# Mise à jour de Python
Lors d'une mise à jour de Python, l'interpréteur risque de ne plus fonctionner.
Dans ce cas, il faut changer le fichier start.sh comme ceci :
* start.sh :
```
container_name=$1
timeout 300 ./container.sh "$container_name"
docker rm -f "$container_name"
```
et faire exécuter une ligne python simple, comme `print("Hello World!")`. Ceci permettra de mettre à jour Python pour toutes les prochaines exécutions.

N'oubliez pas de restaurer le fichier start.sh comme ceci :
* start.sh :
```
container_name=$1
timeout 3 ./container.sh "$container_name"
docker rm -f "$container_name"
```