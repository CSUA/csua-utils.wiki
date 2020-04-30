LDAP stands for lightweight directory access protocol. CSUA uses this protocol to store user credentials and information, manage group membership, and authenticate users.

Tap uses an LDAP server called `slapd` (standalone LDAP daemon) to serve incoming LDAP requests. It operates in TLS mode on port 636. `ldap.csua.berkeley.edu` is a `CNAME` record that points to `tap`

## Queries

### ldapsearch

Using `ldapsearch` on the command line, binding as `robertq` (`-D`), using simple authentication (`-x`), prompting for bind password (`-W`) and searching for entries with the attribute `memberUid` exactly `robertq`.
```
ldapsearch -D "uid=robertq,ou=People,dc=csua,dc=berkeley,dc=edu" -x -W "(memberUid=robertq)"
```

### Python ldap3

See https://github.com/CSUA/csua-backend/blob/master/apps/ldap/utils.py for examples of usage

## Details

The earliest entries in the LDAP database are dated April 23, 2007. It's likely that these entries were imported.

The `posixAccount` objectClass has an additional optional attribute, `sid`. As of April 2020, `sid` is being written but not used anywhere. Relevant attributes are `uid`, `gecos` and `userPassword`. Users can set their own `userPassword` using the ldappasswd utility.

`gecos` is like `Phillip Nunez,notphillip@berkeley.edu`

The `posixGroup` objectClass seems to be unchanged. It has a list of `memberUid`s

### Changing LDAP Schema/Configs

The database schema and configuration is located in `/etc/ldap/`. To make changes to the config or schema, you have to use LDIF files with ldapmodify.

```
olcObjectClasses: {0}( 1.3.6.1.1.1.2.0 NAME 'posixAccount' DESC 'Abstraction o
 f an account with POSIX attributes' SUP top AUXILIARY MUST ( cn $ uid $ uidNu
 mber $ gidNumber $ homeDirectory ) MAY ( userPassword $ loginShell $ gecos $
 description $ sid ) )
```

Additionally, the database is indexed in certain ways to speed up lookups. However, not all query types are optimized. This could be improved in the future.