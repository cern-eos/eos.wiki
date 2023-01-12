The access interface `eos access` has the main purpose to define access control rules to an EOS instance.

## Restricting access by users,group, host or domain name 

The access interface allows to
* manage blacklists of users, groups, hosts, domains or tokens which cannot access the instance via `eos ban` and `eos unban`
* manage whitelists of users, groups, hosts, domains or tokens which can access the instance via `eos allow` and `eos unallow`

If you create a whitelist, only the listed entities are able to connect, otherwise receive an EPERM error. If you have a entry in a whitelist you can still configure a ban on that entry and it will stop access for this entity. 

A ban entry returns for any request which is not FUSE or http access a *WAIT* (`come back in 5 minutes`) response, which means banned clients will hang for 5 minutes and might retry - they are not failed with EPERM.

### Creating _allow_ entries (whitelist)
If we want to allow user `foo` and group `bar` we do:
```
eos allow user foo
eos allow group bar

```
If we want to allow only a particular host we do:
```
eos allow host myhost.my.domain
```

If we want to allow only a particular domain we do:
```
eos allow my,domain
````

*Warning:* keep in mind, that if you put an allow rule for a particular token, all other token don't work anymore!

### Displaying access rules
The current access definitions can be show using:
```
eos access ls
# ....................................................................................
# Allowd Users ...
# ....................................................................................
[ 01 ] foo
# ....................................................................................
# Allowed Groups...
# ....................................................................................
[ 01 ] bar
# ....................................................................................
# Allowed Hosts ...
# ....................................................................................
[ 01 ] myhost.my.domain
# ....................................................................................
# Allowed Domains ...
# ....................................................................................
[ 01 ] my.domain

```

### Removing _allow_ entries (whitelist)
Remove entry after `allow`:
```
eos unallow user foo
eos unallow group bar
eos unallow host myhost.my.domain
eos unallow domain my.domain
```

*Reminder:* access is open for all users,groups,hosts or domains without an _allow_ entry!

### Creating _ban_ entries (blacklist)
_ban_ entries define a blacklist.

To ban a user, group, host, domain or token you use the `ban` subcommand:
```
eos access ban user foo
eos access ban group bar
eos access ban host myhost.my.domain
eos access ban domain my.domain
eos access ban token 1079aad2-927c-11ed-be62-0071c2181e97
```
Clients matching any of these rules will be stalled 5 minutes (receive a *WAIT* response).

*Hint:* if you need to ban a token, the token voucher ID which you specifiy to block it, is shown as logid in the MGM logfile when the _IdMap_ function has been called. If you have the token available you can see the voucher ID by running `eos token --token zteos64:...`. 

The defined blacklists are shown using `eos access ls`:
```
eos access ls
# ....................................................................................
# Banned Users ...
# ....................................................................................
[ 01 ] foo
# ....................................................................................
# Banned Groups...
# ....................................................................................
[ 01 ] bar
# ....................................................................................
# Banned Hosts ...
# ....................................................................................
[ 01 ] myhost.my.domain
# ....................................................................................
# Banned Domains ...
# ....................................................................................
[ 01 ] my.domain
# ....................................................................................
# Banned Tokens ...
# ....................................................................................
[ 01 ] 1079aad2-927c-11ed-be62-0071c2181e97
# ....................................................................................
```
### Removing _ban_ entries (blacklist)

To remove a ban rule, you use the `unban` subcommand:
```
eos access unban user foo
eos access unban group bar
eos access unban host myhost.my.domain
eos access unban domain my.domain
eos access unban token 1079aad2-927c-11ed-be62-0071c2181e97
```

*Reminder:* it is not supported to use wildcards in any of the rule definitions for performance reasons!

 







