# Configuration file description

Description of each option (note that you should modify user-config.json after initialization with the initcfg.sh script):

Name | Explanation | Chinese |
|----------|----------|----------|
Server | the address your server listens | listening address |
| server_ipv6 | the ipv6 address your server listens | ipv6 |
Server_port | server port | listening port |
Local_address | the address your local listens | local address |
Local_port | local port | local port |
Password | password used for encryption | password |
Timeout | in seconds | timeout |
| udp_timeout | in seconds | UDP chain timeout time |
| udp_cache | cache size | UDP chain buffer size |
| method | default: "aes-256-cfb", see Encryption | Encryption |
Protocol | default:"origin" | Protocol plugin, default "origin" |
Protocol_param | default:"" | protocol plug-in parameters, default "" |
| obfs | default: "tls1.2_ticket_auth_compatible" | Obfuscated plug-ins, default "tls1.2_ticket_auth_compatible" |
| obfs_param | default:"" | Obfuscates the plugin parameters, default "" |
Redirect | default:"" | Redirect parameter, default "" |
| dns_ipv6 | default:false | Whether to use IPv6 address preferentially, open when there is IPv6 |
| fast_open | use TCP_FASTOPEN, true / false | Quick Open (Linux Client Only) |
Workers | number of workers, available on Unix/Linux | Threads (Linux Clients Only) |
Verbose | display verbose debug info | display debugging information |
Connect_verbose_info | display connection verbose info | display connection information |
| forbidden_ip | forbidden IP set for outbound | Blocking connection to this IP list |
| forbidden_port | forbidden port set for outbound | block connection to this port list |
| ignore_bind | not bind the IP set | unbound IP list |
Out_bind | force bind this IPv4 IP | Force binding this IPv4 address |
| out_bindv6 | force bind this IPv6 IP | Force binding this IPv6 address |
Additional_ports | additional ports for multiuser mode | Configure additional ports in multi-user mode |
Speed_limit_per_con | rate limit for each connection | single connection speed limit, in KB |
Speed_limit_per_user | rate limit for each user | single user rate limit, in kilobytes |
Black_hostname_list | hostname black list | DNS blacklist |


For a description of each protocol and obfs, see: [Improved Plugin Description] (https://github.com/breakwa11/shadowsocks-rss/wiki/obfs)

Note: The client's protocol and obfs configuration must be consistent with the server unless the server is configured as a compatible plug-in.

Redirect parameter description:

The value is an empty string or a list, for example
"redirect":["bing.com", "cloudflare.com:443"],
The role is to redirect the data to one of the addresses and ports in the list when the linker's data is incorrect (80 is not written to the port) to masquerade as the target server.

Dns_ipv6 parameter description:

True specifies that the server prefers to use IPv6 addresses. It can be used only when the server can access IPv6 addresses. Otherwise, websites with IPv6 addresses cannot be opened.

Black_hostname_list parameter description:

This parameter value is a string separated by English `,`.
For example, how to prevent Baidu from locating a real location:
```
"black_hostname_list": "map.baidu.com,imap.baidu.com,shifen.com",
```
Each domain name is a domain name suffix, ie `map.baidu.com` matches `api.map.baidu.com`, `offnavi.map.baidu.com`, `ulog.imap.baidu.com`.

Under normal circumstances, only the following five items need to be modified:
```
"server_port":8388, //port
"password":"password", //password
"protocol":"origin", //protocol plugin
"obfs": "http_simple", //confuses the plugin
"method":"aes-256-cfb", //encryption
```
## Multi-port configuration

If you want to use multiple users together, write the following configuration:
```
{
    "server":"0.0.0.0",
    "server_ipv6": "[::]",
    "local_address":"127.0.0.1",
    "local_port": 1080,
    "port_password":{
        "80":"password1",
        "443":"password2"
    },
    "timeout": 300,
    "method":"aes-256-cfb",
    "protocol": "auth_sha1_compatible",
    "protocol_param": "",
    "obfs": "http_simple_compatible",
    "obfs_param": "",
    "redirect": "",
    "dns_ipv6": false,
    "fast_open": false,
    "workers": 1
}
```
Modify the port and password according to the format:
```
    "port_password":{
        "80":"password1", //port and password 1
        "443":"password2" //port and password 2
    },
```
If you want to configure a different obfuscation protocol for each port, write the following configuration:
```
{
    "server":"0.0.0.0",
    "server_ipv6":"::",
    "local_address":"127.0.0.1",
    "local_port": 1080,
    "port_password":{
        "8388":{"protocol":"auth_simple", "password":"abcde", "obfs":"http_simple", "obfs_param":""},
        "8389":{"protocol":"origin", "password":"abcde"}
    },
    "timeout": 300,
    "method":"aes-256-cfb",
    "protocol": "auth_sha1_compatible",
    "protocol_param": "",
    "obfs": "http_simple_compatible",
    "obfs_param": "",
    "redirect": "",
    "dns_ipv6": false,
    "fast_open": false,
    "workers": 1
}
```
Modify the port, password, and obfuscation protocol by format. It can also be mixed with the previous format. If a port is not configured with an obfuscation protocol, the following default "obfs" configuration is used.