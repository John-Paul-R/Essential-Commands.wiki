
## Setting home limits

The maximum number of homes players can have is determined by the `home_limit` config
option in `config/EssentialCommands.properties`.

This the `home_limit` field accepts a comma-separated list of integer numbers. The value
supplied has different effects depending on the value of the `use_permissions_api` config
option:

### If `use_permissions_api` is `false` in the config

The lowest value in the `home_limit` list is used for all non-op players. (the rest are ignored)
(you only really have to supply 1)

Example:

```properties
use_permissions_api=false
#...
home_limit=5
```

### If `use_permissions_api` is `true` in the config

Each number corresponds to a permission node that is then generated.

Example:

```properties
use_permissions_api=true
#...
home_limit=1,3,5
```

would generate the permissions:

```txt
essentialcommands.home.limit.1
essentialcommands.home.limit.3
essentialcommands.home.limit.5
```

You can then assign these permissions to users using your permission manager of choice.

OPs have unlimited homes (and other numeric properties), regardless of whetherthe permissions
api is being used.
