GPE uses APIs that are common to Gecko-based applications.  So I would expect it to work in most if not all of them.  These are the results of my initial compatibility tests:

|App                |OS     |Result|
|:------------------|:------|:---|
|Firefox 57 Nightly |Windows|OK in early nightly, broken in more recent one.  Just noting this for now;  will attempt to fix when I have some free time.
|Firefox 55.0       |Windows|OK|
|Firefox 54.0.1     |Windows|OK|
|Firefox 52.0.1     |Ubuntu |OK|
|Firefox 45.0       |Windows|OK|
|Firefox ESR 52.3.0 |Windows|OK|
|Firefox ESR 52.2.1 |Windows|OK|
|Pale Moon 27.4.1   |Windows|OK|
|SeaMonkey 2.46     |Windows|OK|
|Thunderbird 52.2.0 |Windows|Developer Tools -> Scratchpad = Scratchpad error<br />Developer Tools -> Developer Toolbox -> Scratchpad = OK|
|Tor Browser 7.0.2  |Windows|OK|
|Waterfox 54.0.1    |Windows|OK|

[Getting Started](https://github.com/Theemim/GeckoPrefsExporter/wiki/Getting-Started)
