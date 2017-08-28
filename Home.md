# Welcome to IPFIXcol's wiki

[IPFIXcol framework](https://github.com/CESNET/ipfixcol#ipfixcol-framework) consists of:

*  [IPFIXcol](https://github.com/CESNET/ipfixcol/tree/master/base#what)
*  [input](https://github.com/CESNET/ipfixcol/tree/master/base#input), [intermediate](https://github.com/CESNET/ipfixcol/tree/master/base#inter) and [storage](https://github.com/CESNET/ipfixcol/tree/master/base#storage) plugins for the collector
*  [tools](https://github.com/CESNET/ipfixcol#extools) for data processing etc.

IPFIXcol can accept data in valid IPFIX format. See the [list of supported flow exporters](Supported-Flow-Exporters).

## IPFIXcol

IPFIXcol is a flexible IPFIX flow data collector designed to be easily extensible by plugins.

See project statistics on [OpenHub](https://www.openhub.net/p/ipfixcol)

## Plugins

IPFIXcol uses input, intermediate and storage plugins. These plugins can be used to extend the functionality of the collector, e.g. convert data formats, compute statistics, detect anomalies.

For more information about writing plugins for IPFIXcol please refer to the [guide](How-to-write-IPFIXcol-plugins)