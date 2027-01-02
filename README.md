# decent-plugin-history-exclusion-filter-v2
Enhance the "history_exclusion_filter" plugin by Damian.


## Background
Just get my Decent DE1 Pro recently. Enabled the plugin "history_exclusion_fitler" by Damian, which suppose to exclude the cleaning / test / flush from the history, but seemed like not working.

After investigation, notice the beverage_type is not matched. So I have enhanced the plugin to a v2, which ignore the case sensitive.

## Some screenshot
1. Capture during the Cleaning/Forward Flush x5, it will still show when running the clean.
<img src="images/IMG-20270101-WA0036.jpeg" alt="Captured during the Cleaning/Forward Flush x5" width="300">

2. History show previous Cleaning/Forward Flush x5, which triggered my notice.
<img src="images/Screenshot_20270101_153043_Gallery.jpg" alt="The previous Cleaning profile which triggered my notice" width="300">

3. History now show only my Coffee extraction. The Forward Flush x5 do not show anymore.
<img src="images/Screenshot_20270101_153048_Gallery.jpg" alt="History show only coffee extraction" width="300">

## How to use
1. Download the history_exclusion_filter_v2 folder into your Decent tablet, put to the path de1app/plugins.
2. Restart the DE1app.
3. Go to App, extension/plugin, enabled the history_exclusion_filter_v2 and disable the history_exclusion_filter.

## Special thanks
- Many thanks to Damian to create the wonderful plugin.

## No longer maintain
- Posted the issue to Dcamp, and Damian reply and fixed the plugin at v1.5.
[Dcamp's Post](https://decentespresso.com/dcamp/problems/bug-in-history-exclusion-filter-plugin/181771)
<img src="images/dcamp_screenshot.jpeg" alt="Damian's reply" width="300">