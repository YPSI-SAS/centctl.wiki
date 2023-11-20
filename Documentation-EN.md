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

| Paramètre | Description | Exemple |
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

| Paramètre | Description | Exemple |
| --- | --- | --- |
| httpURL | Proxy's IP address and port in HTTP | http://proxy:1234 |
| httpsURL | Proxy's IP address and port in HTTPS | https://proxy:1234 |
| user | Proxy Username | user1 |
| password | Proxy Password | P@s$w0rD |

# Commandes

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

