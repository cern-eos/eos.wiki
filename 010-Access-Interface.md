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

## Redirecting Requests
It is possible to redirect all requests to a new target. Additionally a _hold_ time can be specified, which means that before a redirection happens a request is hold for _hold_ ms. This mechanism can be used to deploy a throttling front-end. 

### Add/Remove a redirects
Redirect all requests to `foo.bar:1094`:
```
eos set redirect foo.bar:1094
```
Redirect all requests to `foo.bar:1094` with a 10ms delay:
```
eos set redirect foo.bar:1094:10
```

Remove a redirection rule:
```
eos rm redirect 
```
## Thread Limiting Rules
The EOS *MGM* process provides a thread-pool to handle user requests. The default setting is to have 8 threads always ready and to dynamically expand the thread-pool to 256 threads if needed. These values are defined in `/etc/xrd.cf.mgm` for the old and `/etc/eos/config/mgm/mgm` for the new configuration `xrd.sched mint 8 maxt 256 idle 64`. _mint_ is the minimum number of threads ready, _maxt_ is the maximum number of threads running, _idle_ is the time after which unused threads are retired. To avoid that a single user (who is running many clients doing more parallel requests than _maxt_) hijacks the MGM thread pool and consumes all resources, it is possible to set the maximum number of threads a single user can use at the same time. 
To define the maximum number of threads per user for any user you do:
```
eos access set limit 500 threads:*
```
To define the maximum number of threads for a specific user _foo_ you do:
```
eos access set limit 100 threads:foo
```
To remove a wildcard rule you do:
```
eos access rm limit threads:*
```
or a specific:
```
eos access rm limit threads:foo
```
Hint: the state of the thread pool and if limits are applied is shown at the end of the `eos ns stat` output:
```
eos ns stat
...
┌────────┬───────┬────────┬─────┬──────┬─────────┬────────────────┐
│     uid│threads│sessions│limit│stalls│stalltime│          status│
└────────┴───────┴────────┴─────┴──────┴─────────┴────────────────┘
    28944       1        1   100      0         1          user-OK 
    80912       8        0    10      0         1          user-OK 
```
* _uid_ - user id
* _threads_ - number of active threads in this moment
* _sessions_ - number of client sessions
* _limit_ - current limit applying to this user (can be a catch all or specific limit)
* _stalls_ - number of times this user has received a stall due to thread-pool excess
* _stalltime_ - time in _seconds_ requests are stalles currently for this user
* _status - `user-OK`:no limit applies `user-LIMIT`: using more than 90% of allowed `user-OL`: exceeding the allowed limit

A user request hitting a thread-pool (with exceeded user limit!) is not served but receives a *WAIT* response: this request is stalled for _stalltime_ seconds and the client can retry the request after the given period has passed. 

*Hint:* thread-limits can lead to longer client starvation periods in some cases of long overload periods because
previous stalls of requests don't change the probability that a client is repeatedly stalled!

## Rate Limiting Rules
It is possible to define a maximum _operations/s_ rate for individual meta-data operations. These limits can be defined for single users and/or for all users (catch-all wildcard limit). First user limits are checked, then catch-all limits for all users. Limits are defined in Hz as natural numbers. A limit of 0 sends a *WAIT 5s* (smeared +- 5s) response to clients for the configured request type. All this is only valid for non-FUSE clients. FUSE clients receive the error EACCES, when a limit is reached to avoid that mounts lock-up!

Examples:
```
 access set limit 100  rate:user:*:OpenRead     : Limit the open for read rate to a frequency of 100 Hz for all users
 access set limit 0    rate:user:ab:OpenRead    : Limit the open for read rate for the ab user to 0 Hz, to continuously stall it
 access set limit 2000 rate:group:zp:Stat       : Limit the stat rate for the zp group to 2kHz
```

The MGM enforces the given operation rate by delaying responses to match the nominal _operation/s_ setting for a given operation/user. 
The behavior changes when a limit is reached and a users exhausts his allowed thread limit or the global thread pool is saturated: the MGM does not regulate anymore the rate but sends *WAIT* responses.  

*Note 1:* when the *WAIT* response mechanism is triggered, it triggers for any kind of operation until no single limit is exceeded anymore! To summarize, if a user excesses his open/s rate and the thread pool, also his deletion commands will get stalled. 

*Note 2:* All limits starting with *Eosxd::* (these are operation counters for FUSE clients!) trigger the severe *WAIT* response mechanism only for the given operation, they have no impact on other operations.

## White or Blacklisting Hosts which can be stalled
For certain use cases we want to exclude limits depending on the client host issuing the commands. An example are for example protocol gateways (e.g. CIFS server), which we don't want to throttle or a backup machinery, which can easily trigger rate limits.

To allow this, one can define a whitelist (which hosts can actually be stalled) or a blacklist (which hosts should never be stalled). 

Examples to define these are shown here:
```
 access stallhosts add stall foo*.bar           : Add foo*.bar to the list of hosts which are stalled by limit rules (white list)
 access stallhosts remove stall foo*.bar        : Remove foo*.bar from the list of hosts which are stalled by limit rules (white list)
 access stallhosts add nostall foo*.bar         : Add foo*.bar to the list of hosts which are never stalled by limit rules (black list)
 access stallhosts remove nostall foo*.bar      : Remove foo*.bar from the list of hosts which are never stalled by limit rules (black list)

```




