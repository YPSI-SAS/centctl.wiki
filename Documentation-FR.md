# Présentation

Centctl est un outil en ligne de commande permettant de contrôler des serveurs Centreon. centctl recherche un fichier appelé config.yaml à la racine du projet pour gérer la connexion aux serveurs Centreon.

Développé en Go, il permet d’exploiter une plateforme Centreon à Distance à partir d’un PC sous Windows, Linux ou MacOs sans installation particulière.


# Fichier de configuration

Le fichier de configuration contient l’ensemble des serveurs accessibles par l’outil centctl et l’option --server obligatoire pour l’ensemble des commandes. 

Créez le fichier config.yaml à la racine du projet. 

Pour déclarer un serveur, utilisez la syntaxe suivante en remplaçant les lettres capitales par vos valeurs :


```yaml
servers:
   - server: "NAMESERVER"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
   - server: "NAMESERVER2"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
```




* NAMESERVER : Nom du serveur qui va être utilisé avec l’option --server. **Attention : **Le nom de chaque serveur doit être unique.
* URL : URL utilisé pour accéder au serveur centreon. Le format est **[https://monserveurcentreon.fr/centreon](https://monserveurcentreon.fr/centreon)** et remplacez monserveurcentreon.fr par le FQDN ou l’IP de votre serveur. **Attention : **Pensez à mettre http si vous utilisez une URL non sécurisée.
* LOGIN : Login que vous utilisez pour vous connecter sur votre serveur. **Attention : **Il faut absolument que cet utilisateur soit administrateur afin d’avoir les droits API.
* PASSWORD : Mot de passe que vous utilisez pour vous connecter sur votre serveur.
* Version : Version de l'API Centreon à utiliser (pour le Realtime uniquement)

### Paramètres obligatoires

| Paramètre | Description | Exemple |
| --- | --- | --- |
| server | Nom du serveur qui va être utilisé avec l’option --server | monServeur |
| url | URL Centreon | https://monserveurcentreon.fr/centreon |
| login | Nom d'utilisateur API | user1 |
| password | Mot de passe de l'utilisateur | P@s$w0rD |
| version | Version API de Centreon à utiliser (Realtime uniquement) | v1 *OU* v2 |

### Serveur par défaut
Vous pouvez également définir un serveur par défaut afin de lancer CentCTL sans avoir besoin du paramètre `--server`.

Pour cela ajoutez le paramètre `default: true` à la suite des paramètres du serveur que vous souhaitez mettre par défaut

```yaml
servers:
   - server: "NAMESERVER"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
     default: true
```

### En cas de certificat auto-signé

Ajoutez le paramètre `insecure: true` à la config du serveur concerné afin de skip la vérification du certificat auo-signé de votre serveur Centreon

```yaml
servers:
   - server: "NAMESERVER"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
     insecure: true
```

### Paramètres en cas d'utlisation d'un Proxy

Dans le cas où vous utilisez un proxy pour un des serveur, ajoutez `proxy` avec les paramètres suivants

```yaml
servers:
   - server: "NAMESERVER"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
     proxy:
      - httpURL: "URLProxy"
      - httpsURL: "URLSProxy"
      - user: "USERNAME"
      - password: "PASSWORD" 
```

| Paramètre | Description | Exemple |
| --- | --- | --- |
| httpURL | Adresse et port de votre proxy en HTTP | http://proxy:1234 |
| httpsURL | Adresse et port de votre proxy en HTTPS | https://proxy:1234 |
| user | Nom d'utilisateur Proxy| user1 |
| password | Mot de passe de l'utilisateur Proxy| P@s$w0rD |

# Commandes

Le tableau suivant inclut une courte description et la syntaxe générale pour chaque commande centctl :


<table>
  <tr>
   <td><strong>Commandes</strong>
   </td>
   <td><strong>Syntaxe</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>acknowledge host 
   </td>
   <td>centctl acknowledge host [options] 
   </td>
   <td>Acquitte un hôte
   </td>
  </tr>
  <tr>
   <td>acknowledge service
   </td>
   <td>centctl acknowledge service [options]
   </td>
   <td>Acquitte un service
   </td>
  </tr>
  <tr>
   <td>add contact
   </td>
   <td>centctl add contact [options]
   </td>
   <td>Ajoute un contact
   </td>
  </tr>
  <tr>
   <td>add host
   </td>
   <td>centctl add host [options]
   </td>
   <td>Ajoute un hôte
   </td>
  </tr>
  <tr>
   <td>add service
   </td>
   <td>centctl add service [options]
   </td>
   <td>Ajoute un service
   </td>
  </tr>
  <tr>
   <td>completion
   </td>
   <td>centctl completion
   </td>
   <td>Génère le fichier pour l’auto-completion
   </td>
  </tr>
  <tr>
   <td>delete contact
   </td>
   <td>centctl delete contact [options]
   </td>
   <td>Supprime un contact
   </td>
  </tr>
  <tr>
   <td>export
   </td>
   <td>centctl export [options]
   </td>
   <td>Exporte la configuration d’un poller
   </td>
  </tr>
  <tr>
   <td>import
   </td>
   <td>centctl import [options]
   </td>
   <td>Importe dans Centreon des objets (hôtes, services et/ou contacts) contenus dans un fichier csv
   </td>
  </tr>
  <tr>
   <td>list contact
   </td>
   <td>centctl list contact [options]
   </td>
   <td>Liste les contacts
   </td>
  </tr>
  <tr>
   <td>list host
   </td>
   <td>centctl list host [options]
   </td>
   <td>Liste les hôtes configurés
   </td>
  </tr>
  <tr>
   <td>list poller
   </td>
   <td>centctl list poller [options]
   </td>
   <td>Liste les pollers
   </td>
  </tr>
  <tr>
   <td>list realtimeHost
   </td>
   <td>centctl list realtimeHost [options]
   </td>
   <td>Liste les hôtes en utilisation
   </td>
  </tr>
  <tr>
   <td>list realtimeService
   </td>
   <td>centctl list realtimeService [options]
   </td>
   <td>Liste les services en utilisation
   </td>
  </tr>
  <tr>
   <td>list service
   </td>
   <td>centctl list service [options]
   </td>
   <td>Liste les services configurés
   </td>
  </tr>
  <tr>
   <td>list template
   </td>
   <td>centctl list template [options]
   </td>
   <td>Liste les templates service ou hôte
   </td>
  </tr>
  <tr>
   <td>show host
   </td>
   <td>centctl show host [options]
   </td>
   <td>Affiche les informations d’un hôte
   </td>
  </tr>
  <tr>
   <td>show service
   </td>
   <td>centctl show service [options]
   </td>
   <td>Affiche les informations d’un service
   </td>
  </tr>
  <tr>
   <td>version
   </td>
   <td>centctl version
   </td>
   <td>Affiche la version du produit
   </td>
  </tr>
</table>



# Options

Le tableau suivant indique les options optionnels et_ **obligatoires**_ pour chaque commande et une courte description pour chaque :


<table>
  <tr>
   <td><strong>Commandes</strong>
   </td>
   <td><strong>Options</strong>
   </td>
   <td><strong>Utilisation</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="4" >acknowledge
<p>
add
<p>
delete
<p>
export
<p>
import
<p>
list
<p>
show
   </td>
   <td>--config
   </td>
   <td>Fichier de configuration, par défaut “config.yaml”
   </td>
  </tr>
  <tr>
   <td>--DEBUG
   </td>
   <td>Active le débogage 
   </td>
  </tr>
  <tr>
   <td>--help ou -h
   </td>
   <td>Active l’aide
   </td>
  </tr>
  <tr>
   <td><strong><em>--server </em></strong>
   </td>
   <td><strong>Nom du serveur</strong>
   </td>
  </tr>
  <tr>
   <td>acknowledge
   </td>
   <td><strong><em>--comment ou -c</em></strong>
   </td>
   <td><strong><em>Commentaire d’acquittement</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >acknowledge service
   </td>
   <td><strong><em>--description ou -d</em></strong>
   </td>
   <td><strong><em>Nom du service à acquitter</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--hostName ou -n</em></strong>
   </td>
   <td><strong><em>Nom de l’hôte auquel est rattaché le service</em></strong>
   </td>
  </tr>
  <tr>
   <td>acknowledge host
   </td>
   <td><strong><em>--hostName ou -n</em></strong>
   </td>
   <td><strong><em>Nom de l’hôte à acquitter</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="5" >add contact
   </td>
   <td>--admin
   </td>
   <td>Si le contact est administrateur ou non, par défaut non administrateur
   </td>
  </tr>
  <tr>
   <td><strong><em>--email ou -e</em></strong>
   </td>
   <td><strong><em>Email du contact</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--fullName ou -f</em></strong>
   </td>
   <td><strong><em>Nom entier du contact</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--login ou -l</em></strong>
   </td>
   <td><strong><em>Login du contact</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--password ou -p</em></strong>
   </td>
   <td><strong><em>Mot de passe du contact</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="7" >add host
   </td>
   <td><strong><em>--addresseIP ou -i</em></strong>
   </td>
   <td><strong><em>Adresse IP de l’hôte</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--alias ou -a</em></strong>
   </td>
   <td><strong><em>Alias de l’hôte</em></strong>
   </td>
  </tr>
  <tr>
   <td>--apply
   </td>
   <td>Exporte la configuration du poller
   </td>
  </tr>
  <tr>
   <td>--hostGroup ou -g
   </td>
   <td>Nom du groupe si il appartient à un groupe
   </td>
  </tr>
  <tr>
   <td><strong><em>--name ou -n </em></strong>
   </td>
   <td><strong><em>Nom de l’hôte</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--poller ou -p</em></strong>
   </td>
   <td><strong><em>Poller auquel l’hôte est rattaché</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--template ou -t</em></strong>
   </td>
   <td><strong><em>Template de l’hôte</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="4" >add service 
   </td>
   <td>--apply
   </td>
   <td>Exporte la configuration du poller
   </td>
  </tr>
  <tr>
   <td><strong><em>--description ou -d</em></strong>
   </td>
   <td><strong><em>Nom du service</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--hostName ou -n</em></strong>
   </td>
   <td><strong><em>Nom de l’hôte auquel il appartient</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--template ou -t</em></strong>
   </td>
   <td><strong><em>Template du service</em></strong>
   </td>
  </tr>
  <tr>
   <td>delete contact
   </td>
   <td><strong><em>--name ou -n</em></strong>
   </td>
   <td><strong><em>Login du contact</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2">export [typeObjet]
   </td>
   <td><strong><em>--all </em></strong>
   </td>
   <td><strong><em>Exporte tous les objets du type choisi (Exemple: host, contact, all) </em></strong>
   </td>
     <tr>
   <td><strong><em>--file ou -f</em></strong>
   </td>
   <td><strong><em>Définir le nom du fichier CSV de l'export</em></strong>
   </td>
  </tr>
  </tr>
  <tr>
   <td rowspan="2" >import
   </td>
   <td>--apply
   </td>
   <td>Exporte la configuration du poller
   </td>
  </tr>
  <tr>
   <td><strong><em>--file ou -f</em></strong>
   </td>
   <td><strong><em>Définir le nom du fichier contenant les objets à importer</em></strong>
   </td>
  </tr>
  <tr>
   <td>list
   </td>
   <td>--output
   </td>
   <td>Type de sortie (json, yaml, text, csv), par défaut json
   </td>
  </tr>
  <tr>
   <td>list template
   </td>
   <td><strong><em>--object ou -o </em></strong>
   </td>
   <td><strong><em>Définir quels templates (host ou service)</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="4" >list realtimeHost
   </td>
   <td>--limit ou -l 
   </td>
   <td>Nombre d’hôtes à afficher, par défaut 60
   </td>
  </tr>
  <tr>
   <td>--poller ou -p
   </td>
   <td>ID du poller 
   </td>
  </tr>
  <tr>
   <td>--state ou -s
   </td>
   <td>État des hôtes à afficher (up, down, all ou unrea), par défaut all
   </td>
  </tr>
  <tr>
   <td>--viewType ou -v
   </td>
   <td>Type d’hôte à afficher (all ou unhandled), par défaut all
   </td>
  </tr>
  <tr>
   <td rowspan="4" >list realtimeService
   </td>
   <td>--limit ou -l 
   </td>
   <td>Nombre de services à afficher, par défaut 60
   </td>
  </tr>
  <tr>
   <td>--poller ou -p
   </td>
   <td>ID du poller
   </td>
  </tr>
  <tr>
   <td>--state ou -s
   </td>
   <td>État des services à afficher (all, warning, critical, ok ou unknown), par défaut all
   </td>
  </tr>
  <tr>
   <td>--viewType ou -v
   </td>
   <td>Type de service à afficher (all ou unhandled), par défaut all
   </td>
  </tr>
  <tr>
   <td>show host
   </td>
   <td><strong><em>--name ou -n </em></strong>
   </td>
   <td><strong><em>Nom de l’hôte</em></strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >show service
   </td>
   <td><strong><em>--description ou -d</em></strong>
   </td>
   <td><strong><em>Nom du service</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>--nameHost ou -n</em></strong>
   </td>
   <td><strong><em>Nom de l’hôte auquel est rattaché le service</em></strong>
   </td>
  </tr>
</table>



# 


# Option de sortie

Le format de sortie par défaut pour toutes les commandes centctl list est le format json. Pour afficher les objets dans votre fenêtre de terminal dans un autre format, vous pouvez ajouter l’option --output à une des commandes centctl list.


## Syntaxe


```
centctl list [object] --output <format_sortie>
```


Les formats de sortie suivants sont pris en charge :


<table>
  <tr>
   <td><strong>Format de sortie</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>--output json
   </td>
   <td>Affiche les objets de l’API formatés en JSON
   </td>
  </tr>
  <tr>
   <td>--output yaml
   </td>
   <td>Affiche les objets de l’API formatés en YAML
   </td>
  </tr>
  <tr>
   <td>--output text
   </td>
   <td>Affiche les objets de l’API dans le format texte
   </td>
  </tr>
  <tr>
   <td>--output csv
   </td>
   <td>Affiche les objets de l’API formatés en CSV
   </td>
  </tr>
</table>



### Exemple

Dans cet exemple, la commande suivante affiche les détails des contacts contenus dans le serveur Centreon SERVER1 formaté en YAML : 


```
$ centctl list contact --output yaml --server SERVER1
```






# Fichier csv

Le fichier csv est utilisé lors de la commande centctl import. Il doit être placé à la racine du projet et obligatoirement porté l’extension .csv .


## Exemple 

Dans cet exemple, la commande suivante permet d’importer les éléments contenus dans le fichier createObject.csv vers le serveur Centreon SERVER1 et d’exporter la configuration des pollers modifiés :


```
$ centctl import -f createObject.csv --server SERVER1 --apply
```



## Syntaxe

Grâce à cette commande vous pouvez créez des contacts, des hôtes et des services. La première colonne permet de spécifier l’objet.


```
contact,full name,login,email,password,admin
host,name,alias,IPaddress,templateHost,pollerName,hostGroup
service,hostName,description,templateService
```


Ci-dessous un tableau représentant des exemples :


<table>
  <tr>
   <td><strong>Exemple</strong>
   </td>
   <td><strong>Syntaxe dans le csv</strong>
   </td>
  </tr>
  <tr>
   <td>Un service
   </td>
   <td>service,HostTest,ServiceDescription,TemplateService
   </td>
  </tr>
  <tr>
   <td>Un hôte appartenant à un groupe
   </td>
   <td>host,HostTest,HostTest,127.0.0.1,TemplateHost,Central,group_test
   </td>
  </tr>
  <tr>
   <td>Un hôte n’appartenant pas à un groupe
   </td>
   <td>host,HostTest2,HostTest2,127.0.0.1,TemplateHost,Central,
   </td>
  </tr>
  <tr>
   <td>Un contact administrateur
   </td>
   <td>contact,Pierre Allain,pierre,pierreallain@mail.com,pierrepassword,admin
   </td>
  </tr>
  <tr>
   <td>Un contact non administrateur
   </td>
   <td>contact,Paul Allain,paul,paulallain@mail.com,paulpassword,
   </td>
  </tr>
</table>


**Attention : **lorsque vous ajoutez un hôte sans groupe ou un contact non administrateur, pensez à mettre une virgule en fin de ligne.

Vous pouvez ajouter des commentaires dans votre csv en utilisant # au début de votre ligne. Exemple :


```
#Je suis un commentaire
```



# Utiliser l’auto-complétion


## Installer bash-completion

Vous pouvez l’installer avec `$ apt-get install bash-completion`

La commande ci-dessus créée /usr/share/bash-completion/bash_completion, qui est le script principal de bash-completion. En fonction de votre gestionnaire de paquets, vous devez manuellement sourcer ce fichier dans votre ~/.bashrc .

Il vous suffit de recharger votre shell avec la commande $ source ~/.bashrc et de lancer $ type _init_completion. Si la commande réussit, vous ête déjà configuré, sinon ajoutez la ligne suivante à votre fichier ~/.bashrc :


```
source /usr/share/bash-completion/bash_completion
```


Rechargez votre shell et vérifiez que bash-completion est correctement installé en tapant


```
$ type _init_completion. 
```



## Activer l’auto-completion de centctl

Ajoutez le script de complétion dans le répertoire /etc/bash_completion.d :


```
$ centctl completion >/etc/bash_completion.d/centctl
```


Après avoir rechargé votre shell, l’auto-completion devrait fonctionner.

 


# Exemples d’utilisation

Voici quelques exemples pour vous familiariser avec des commandes de centctl :


> Ajouter un contact Paul au serveur SERVER1
> ```bash
> centctl add contact -f "Paul Allain" -l paul -p passPaul -e paul@mail.com --server SERVER1
> ```

> Supprimer un contact de login paul sur le serveur SERVER1
> ```bash
> centctl delete -n paul --server SERVER1
> ```

> Pour voir en détail les informations d'un service du serveur SERVER1
> ```bash
> centctl show service -d service1 -n host13 --server SERVER1
> ```

> Acquitter un service "service1" appartenant à l'hôte "host13" du serveur SERVER1
> ```bash
> centctl acknowledge service -d service1 -n host13 -c "acquittement par CLI" --server SERVER1
> ```

> Importer des objets contenus dans le fichier createObject.csv au serveur SERVER1 et #exporter la configuration des pollers modifiés
> ```bash
> centctl import -f createObject.csv --server SERVER1 --apply
> ```

> Exporter la configuration du poller central du serveur SERVER1
> ```bash
> centctl export -n central --server SERVER1
> ```

> Lister en format YAML les services temps réel en état critique non acquitté du serveur #SERVER1
> ```bash
> centctl list realtimeService -s critical -v unhandled --output yaml --server serv_YPSI_20
> ```

