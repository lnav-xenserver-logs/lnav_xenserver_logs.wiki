The function formatting the log messages of xapi in the different XenServer releases:
* for XS Cream: the [`make_log_message` function](https://github.com/xenserver/xen-api-libs/blob/cream-bugfix/log/debug.ml#L151) found in `log/debug.ml` in the [cream-bugfix](https://github.com/xenserver/xen-api-libs/tree/cream-bugfix) branch of `xen-api-libs`.
* in XS Dundee, xapi has moved to the new `Debug` module in xcp-idl: [xenserver/xen-api@ ab4a34f](https://github.com/xenserver/xen-api/commit/ab4a34fad5379381ec4e72375effd35413768ddd). From Dundee up to the newest development version of XS (Inverness), the [`format`
function](https://github.com/xapi-project/xcp-idl/blob/master/lib/debug.ml#L110),
found in the `lib` directory of the [xcp-idl
repository](https://github.com/xapi-project/xcp-idl) is responsible for formatting log messages. The formatting of the log messages has not changed since Dundee.