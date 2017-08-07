#### Example 1:
Problem: You want to export prefs with names that match the [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) `/telemetry|reporting/i`.  Solution: set the filter properties like so:
```
include:           /telemetry|reporting/i,
exclude:           undefined,
reMatchPrefName:   true,
reMatchPrefValue:  false,
```

#### Example 2:
Problem: You want to export prefs with values that look like HTTP or HTTPS URLs.  Solution: set the filter properties like so:
```
include:           /^https?:\/\/.+/i,
exclude:           undefined,
reMatchPrefName:   false,
reMatchPrefValue:  true,
```
#### Example 3:
Problem: You want to export prefs with names or values that match `/privacy/i` but you don't want to include prefs that you already know about.  Solution: First create an array of the pref names you want to exclude and add that to the GeckoPrefsExporter source:
```
var excArray = [
  "privacy.clearOnShutdown.cache",
  "privacy.clearOnShutdown.cookies",
  "privacy.clearOnShutdown.downloads",
  "privacy.clearOnShutdown.formdata",
];
```
Then set the filter properties like so:
```
include:           /privacy/i,
exclude:           excArray,
reMatchPrefName:   true,
reMatchPrefValue:  true,
```

#### Example 4:
Problem: You want to export prefs that are on your reference list but are set to a different value.  Solution: Create an array of arrays containing the name:value pairs you want and an include function.  Add both of those to the GeckoPrefsExporter source:
```
var refPrefs = [
  ["privacy.clearOnShutdown.cache", true],
  ["privacy.clearOnShutdown.cookies", true],
  ["privacy.clearOnShutdown.downloads", true],
  ["privacy.clearOnShutdown.formdata", true],
];

function incFunc(pref) {
  var index = refPrefs.findIndex(function(refPref) {
    return((pref.name === refPref[0]) && (pref.value !== refPref[1]));
  });
  return(index >= 0);
}
```
Then set the filter properties like so:
```
include:           incFunc,
exclude:           undefined,
reMatchPrefName:   true,  // Showing it, but doesn't apply because no RegExp filter
reMatchPrefValue:  true,  // Showing it, but doesn't apply because no RegExp filter
```

#### Notes:
If you modify the source of GeckoPrefsExporter while in Scratchpad the changes will not be automatically saved.  If you want to keep your changes you will have to save them.  You could, if you wanted to, create several copies of GeckoPrefsExporter where each one performs a different type of filtered export.