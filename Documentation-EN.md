# Presentation

CentCTL is a command-line tool for managing your Centreon platform
Developped in GO, it allows you to exploit your Centreon Platform from Windows, Linux or MacOS without any specific installation

# Configuration File

Configuration file contain all your Centreon Servers reachable by CentCTL, with all data to use Centreon's API, with a server name for each, to target a specific server with the `--server` flag

Create `config.yaml` file at the project's root. You can create this file somewhere else if you specify the complete path of the file in the environment variable `CENTCTL_CONF`

Example for Linux:
```bash
export CENTCTL_CONF=/home/mister/centctl/config.yaml
```

To declare a server, use the following syntax, replacing the capital letters with your values:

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

### Mandatory parameters

| Parameter | Description | Example |
| --- | --- | --- |
| server | Server's name which will be use with --server flag | myServer |
| url | URL Centreon | https://monserveurcentreon.fr/centreon |
| login | API Centreon Username | user1 |
| password | User's password | P@s$w0rD |
| version | API's version to use (for Realtime commands) | v1 *OR* v2 |

### Default server

You can also define a default server to use CentCTL without the `--server` flag

To define a default server, add `default: true` under your server parameters you want to use by default


```yaml
servers:
   - server: "NAMESERVER"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
     default: true
```

### In case of auto-signed certificate

Add `insecure: true` to your server parameters to skip the auto-signed certificate verification step of your Centreon Server


```yaml
servers:
   - server: "NAMESERVER"
     url: "URL" 
     login: "LOGIN"
     password: "PASSWORD"
     version: VERSION
     insecure: true
```

### Parameters in case of Proxy


If you need to pass through a proxy server to reach your Centreon Server, add `proxy` under you server config and add this parameters 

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

| Parameter | Description | Example |
| --- | --- | --- |
| httpURL | Proxy's IP address and port in HTTP | http://proxy:1234 |
| httpsURL | Proxy's IP address and port in HTTPS | https://proxy:1234 |
| user | Proxy Username | user1 |
| password | Proxy Password | P@s$w0rD |

# Commands

This table describe general syntax for each CentCTL commands with a short description:


<table>
  <tr>
   <td><strong>Command</strong>
   </td>
   <td><strong>Syntax</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>acknowledge host 
   </td>
   <td>centctl acknowledge host [options] 
   </td>
   <td>Acknowledge an host
   </td>
  </tr>
  <tr>
   <td>acknowledge service
   </td>
   <td>centctl acknowledge service [options]
   </td>
   <td>Acknowledge a service
   </td>
  </tr>
  <tr>
   <td>add contact
   </td>
   <td>centctl add contact [options]
   </td>
   <td>Add a contact
   </td>
  </tr>
  <tr>
   <td>add host
   </td>
   <td>centctl add host [options]
   </td>
   <td>Add an host
   </td>
  </tr>
  <tr>
   <td>add service
   </td>
   <td>centctl add service [options]
   </td>
   <td>Add a service
   </td>
  </tr>
  <tr>
   <td>completion
   </td>
   <td>centctl completion
   </td>
   <td>Generate auto completion file
   </td>
  </tr>
  <tr>
   <td>delete contact
   </td>
   <td>centctl delete contact [options]
   </td>
   <td>Delete a contact
   </td>
  </tr>
  <tr>
   <td>export
   </td>
   <td>centctl export [options]
   </td>
   <td>Export Centreon objects in CSV
   </td>
  </tr>
  <tr>
   <td>import
   </td>
   <td>centctl import [options]
   </td>
   <td>Import Centreon Objects from a CSV File
   </td>
  </tr>
  <tr>
   <td>list contact
   </td>
   <td>centctl list contact [options]
   </td>
   <td>List contacts
   </td>
  </tr>
  <tr>
   <td>list host
   </td>
   <td>centctl list host [options]
   </td>
   <td>List hosts
   </td>
  </tr>
  <tr>
   <td>list poller
   </td>
   <td>centctl list poller [options]
   </td>
   <td>List pollers
   </td>
  </tr>
  <tr>
   <td>list realtimeHost
   </td>
   <td>centctl list realtimeHost [options]
   </td>
   <td>List monitored hosts
   </td>
  </tr>
  <tr>
   <td>list realtimeService
   </td>
   <td>centctl list realtimeService [options]
   </td>
   <td>List monitored services
   </td>
  </tr>
  <tr>
   <td>list service
   </td>
   <td>centctl list service [options]
   </td>
   <td>List configured services
   </td>
  </tr>
  <tr>
   <td>list template
   </td>
   <td>centctl list template [options]
   </td>
   <td>List service's templates and host's templates
   </td>
  </tr>
  <tr>
   <td>show host
   </td>
   <td>centctl show host [options]
   </td>
   <td>Print specific host configuration
   </td>
  </tr>
  <tr>
   <td>show service
   </td>
   <td>centctl show service [options]
   </td>
   <td>Print specific service configuration
   </td>
  </tr>
  <tr>
   <td>version
   </td>
   <td>centctl version
   </td>
   <td>Print CentCTL version
   </td>
  </tr>
</table>

# Output format

CentCTL's output format by default is JSON
To change the output format, add the flag `--output` with the wanted format


## Syntax


```bash
centctl list [object] --output <output_format>
```


Supported output format are :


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
   <td>Set output format to JSON
   </td>
  </tr>
  <tr>
   <td>--output yaml
   </td>
   <td>Set output format to YAML
   </td>
  </tr>
  <tr>
   <td>--output text
   </td>
   <td>Set output format to text format
   </td>
  </tr>
  <tr>
   <td>--output csv
   </td>
   <td>Set output format to CSV
   </td>
  </tr>
</table>



### Example

In this example, this command will list contacts from SERVER1 in YAML

```bash
centctl list contact --output yaml --server SERVER1
```






# CSV File

Le fichier csv est utilisé lors de la commande centctl import. Il doit être placé à la racine du projet et obligatoirement porté l’extension .csv .

CSV files are used with the `import` command to add Centreon objects. You can find CSV format for each object type in the [`exemple` folder of the project]("https://github.com/YPSI-SAS/centctl/tree/master/exemple")


## Syntaxe


Here the CSV syntax to import Contact, Hosts and Services

```csv
contact,full name,login,email,password,admin
host,name,alias,IPaddress,templateHost,pollerName,hostGroup
service,hostName,description,templateService
```





<table>
  <tr>
   <td><strong>Example</strong>
   </td>
   <td><strong>CSV Syntax</strong>
   </td>
  </tr>
  <tr>
   <td>A service
   </td>
   <td>service,HostTest,ServiceDescription,TemplateService
   </td>
  </tr>
  <tr>
   <td>An host member of an hostgroup
   </td>
   <td>host,HostTest,HostTest,127.0.0.1,TemplateHost,Central,group_test
   </td>
  </tr>
  <tr>
   <td>An host without hostgroup
   </td>
   <td>host,HostTest2,HostTest2,127.0.0.1,TemplateHost,Central,
   </td>
  </tr>
  <tr>
   <td>A contact with admin rights
   </td>
   <td>contact,Pierre Allain,pierre,pierreallain@mail.com,pierrepassword,admin
   </td>
  </tr>
  <tr>
   <td>A contact without admin rights
   </td>
   <td>contact,Paul Allain,paul,paulallain@mail.com,paulpassword,
   </td>
  </tr>
</table>


**WARNING :** When you add an host without hostgroup or a contact without admin rights, put a `,` at the end of the line 

You can also add commantary to your CSV file. Example :


```
#I'm a commentary
```


## Examples

In this example, this command will import described objects in the `createObject.csv` file on SERVER1 server and will apply config to concerned pollers with the `--apply` flag 

```bash
centctl import -f createObject.csv --server SERVER1 --apply
```

You can also export objects from a server and import this objects to another server with a one-line command
This command will export all hosts from SERVER1 and import them directly to SERVER2

```bash
centctl --server SERVER1 export host --all | centctl --server SERVER2 import
```

# Use auto-completion


## Install bash-completion

Install bash-completion with the next command

> For Debian/Ubuntu:
> ```bash
> apt-get install bash-completion
> ```

> For RHEL:
> ```bash
> yum install bash-completion
> ```

This command create `/usr/share/bash-completion/bash_completion` script. You need to add this script on your `~/.bashrc` file with the next line:

```bash
source /usr/share/bash-completion/bash_completion
```

Reload you shell and check if bash-completion is correctly installed with this command

```bash
type _init_completion. 
```



## Enable CentCTL auto-completion

Generate the CentCTL auto-completion script in the /etc/bash_completion.d folder with this command:

```bash
centctl completion >/etc/bash_completion.d/centctl
```

Then reload your shell

CenCTL auto-completion is now set !

# Command Examples

Here some CentCTL commands examples:


> Create "paul" user on SERVER1
> ```bash
> centctl add contact -f "Paul Allain" -l paul -p passPaul -e paul@mail.com --server SERVER1
> ```

> Delete "paul" user from SERVER1
> ```bash
> centctl delete -n paul --server SERVER1
> ```

> Show hosts13's service1 configuration from SERVER1
> ```bash
> centctl show service -d service1 -n host13 --server SERVER1
> ```

> Acknowledge hosts13's service1 with a commentary from SERVER1
> ```bash
> centctl acknowledge service -d service1 -n host13 -c "acquittement par CLI" --server SERVER1
> ```

> Import Centreon objects from "createObject.csv" file to SERVER1
> ```bash
> centctl import -f createObject.csv --server SERVER1 --apply
> ```

> Show in YAML unacknowledged services in Critical status from serv_YPSI_20 server
> ```bash
> centctl list realtimeService -s critical -v unhandled --output yaml --server serv_YPSI_20
> ```

