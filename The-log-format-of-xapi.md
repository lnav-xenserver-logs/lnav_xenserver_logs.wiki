The function formatting the log messages of xapi in the different XenServer releases:
* for XS Inverness: the [`format`
function](https://github.com/xapi-project/xcp-idl/blob/master/lib/debug.ml#L110),
found in the `lib` directory of the [xcp-idl
repository](https://github.com/xapi-project/xcp-idl).
* for XS Cream: the [`make_log_message` function](https://github.com/xenserver/xen-api-libs/blob/cream-bugfix/log/debug.ml#L151) found in the `log/debug.ml` in the [cream-bugfix](https://github.com/xenserver/xen-api-libs/tree/cream-bugfix) branch of `xen-api-libs`.