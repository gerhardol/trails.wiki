## Contents

- [Create Trail](#create-trail)
    - [Create from Splits](#create-from-splits)
    - [Select on Map](#select-on-map)
- [Edit Trail](#edit-trail)
    - [Add by selecting on map](#add-by-selecting-on-map)
    - [Edit position](#edit-position)
- [Examples](#examples)
    - [Compare to similar activities](#compare-to-similar-activities)
        - [Background](#background)
        - [Create Trail](#create-trail)
        - [Compare Activities](#compare-activities)
    - [Hills](#hills)
        - [Create Hill Trail](#create-hill-trail)
        - [Compare Hills](#compare-hills)
    - [Find activities close to location](#find-activities-close-to-location)
    - [Compare Data Sources](#compare-data-sources)
        - [GPS point to device distance difference](#gps-point-to-device-distance-difference)
        - [Multiple Data Sources](#multiple-data-sources)
        - [Separate Elevation Tracks](#separate-elevation-tracks)
        - [Barometric Elevation Adjustment](#barometric-elevation-adjustment)
        - [Apply Device Elevation to Activity](#apply-device-elevation-to-activity)
        - [Trail to filter, see Splits](#trail-to-filter-see-splits)
        - [Grade Adjusted Pace Course](#grade-adjusted-pace-course)
    - [Dot-Racing](#dotracing)
    - [920XT Example](#920xt-example)
        - [Background](#background)
        - [Setup](#setup)
        - [Hints](#hints)
        - [Analysis](#analysis)
        - [Results](#results)

<!-- end toc 3 -->
<!-- toc generated with ./util/github_toc.rb 3 Tutorials.md Tutorials.md -->

You can create a trail from the splits in the current activity (edit the Reference Activity) or by selecting points on the route view.

# Create Trail #
## Create from Splits ##
  * Select one or more activities in Daily Activity or Reports view. Ctrl-click or Day/Week/Month in Daily Activity, summary line in Reports view.
  * Select trail in the drop down list: _Splits_ (for all Laps) or _Reference Activity_ (Active laps only)
  * If you have selected more than one activity, you may need to set the reference result for the activity: Right click result list to set reference activity.
  * Select _Edit_ button (the pen).
  * Edit the Trail name and radius as seen below.
  * Optionally adjust the position of trail points by selecting a point in the list, then dragging the points on the map.

## Select on Map ##
  * Select a single activity (in Daily Activity or Reports view).

  * Ensure that the trails currently has selected points.

![](images/add_trail_1.jpg)

  * In Route Explore mode, click the GPS point that marks the beginning of the trail. A "small" selection will select one point, a longer will select both the beginning and the end as points. It is possible to multi select on the route too [Multi Select](Features#list-route-chart-interaction) or Ctrl-click in the graph. (In ST2 you can select subsequent GPS points on the route by holding down Ctrl, see [here](images/add_trail_3.jpg).)

![](images/add_trail_2.jpg)

  * Press the _Add_ button. ![](images/add_button.jpg)

  * Press No in the popup to add a new trail (Yes to create a copy if the trail is generated, add to current if the trail is user defined).

  * Give the trail a name, and specify a radius to be used for each point of the trail. Optionally unselect Required option (see [Partial Trails](Features#partial-trails)) and set a name for points.

![](images/add_trail_4.jpg)

  * Press _Add_ ![](images/add_button.jpg), position the point on the map with drag&drop

  * You have now added a trail. To add more points after creation, see [Edit Trail](Tutorials#edit-trail).

![](images/add_trail_5.jpg)

# Edit Trail #
Note: When editing a trail, the trail matching is more forgiving and for instance shows matches also if they are not in order, to support editing the trail.

## Add by selecting on map ##
Similar to [Select on Map](Tutorials#select-on-map).

  * Select a single activity (in Daily Activity or Reports view).
  * Select the trail to edit.
  * Select a point on the map (more than one can be selected, see [Select on Map](Tutorials#select-on-map)).
  * Press _Add_ button ![](images/add_button.jpg).
  * Press Yes to add to current trail.
  * By default, the point is added after the current point in the trail. Use Arrow buttons to move the point to correct position.
  * Use refresh to check the trail points for the current activity. Note that the position calculation also displays points out-of-order compared to normal trail calculations, so what matches in Edit trail may not match normal trails.

## Edit position ##
  * (Optionally) Add a new trail point.
  * Double click any of the fields: Latitude, Longitude, Name, Distance or Time.
  * Update values. Distance and Time is related to the activity. When done press Tab to leave the field, Esc to cancel.

# Examples #
## Compare to similar activities ##
### Background ###
I run similar tracks regularly. These are especially interesting to compare for me. The tracks are standardized, with minor variations, so comparing makes sense. As the tracks are quite short and run with colleagues at maximum speed, the performance is an indication of the current fitness.
All these tracks start with a warmup, stretching then the fast part. There is a slower lap in the middle for one of the tracks (on the top of a hill), occasionally there is a cooldown too.

Before Trails, I used Active/Rest laps to mark the interesting (fast) parts as active. The lap classification is mostly automatic, by using [MiscPlugin](/gerhardol/sporttracks-miscplugin/wiki/MiscPlugin#detect-rest-laps). However, there are still differences in the taken path.
This shows the time/distance/average pace. However, there are no graphs (other than split times) and not possible to simply compare details between activities.

### Create Trail ###
See [Create from Splits](Tutorials#create-from-splits) to create from one of the activities, using the trail 'Reference Activity'.
Some [editing](Tutorials#edit-position) for positions is often necessary.
As I have set Active laps for the activity, the trail is mostly OK already. However, I often move the start point a few meters after the normal start and the end a few meters early. This will include most situations.
If there are alternatives (like winter routes) or common detours, I edit the points accordingly: Moved to better positions or set as non-mandatory.

### Compare Activities ###
First, the activities to be searched have to be selected. This could be done by searching for activities in the Reports view. However, I normally view a single activity (in Daily Activity or Reports), then press 'i' in the [Result List](Features#result-list) to insert activities in the same category.

As the name of the activity is set at [import](Features#activity-import), the trail is normally selected when selecting the Trails activity page. Otherwise select the name of the Trail in the dropdown list.

The results are shown on the map. To see the results in the chart, select with Ctrl-Click or Shift-Click in the list.

As only active laps are interesting to me, I use 'a' to handle rest laps as pauses. The graph I am interested in is Delta Time over Distance, so that is used as the left side chart. Often Elevation and PaceSpeed is interesting, but many charts are confusing. Therefore 'r' [graph keyboard shortcut](Features#graph) is used to show these for the reference result only.
As the difference graphs should compare the same parts, options [trailpoint-synchronization](Features#trailpoint-synchronization) and [Resync Diff at Trail Points](Features#resync-diff-at-trail-points) are used.

To distinguish charts for an activity, deselect/select it in the list to mark charts. Similar, to see all charts for an axis, click the axis to mark charts.

In specific situation, delete trail results and change result colors.

## Hills ##
Compare specific snippets of an activity, for instance hills and sprint sections.

### Create Hill Trail ###
To compare a special section, it is often easier to select the trails points [one by one](Tutorials#add-by-selecting-on-map). The options to create from complete activities often requires deleting points.

### Compare Hills ###
See [Comparing](Features#comparing), except that the Trail often have to be selected explicitly (automatic Trail selection is done if the name matches, otherwise another match is selected, which may not be the desired Trail).

## Find activities close to location ##
  * Create activity with one point.
  * Set the desired activities.
  * Use menu option "Add inbound activities as results" to see them on the map.

## Compare Data Sources ##
Compare the data from several data sources.
Some general hints:
  * For tracks recorded at the same time, normally differences based on Time is preferred with [Trailpoint Synchronization](Features#trailpoint-synchronization) deactivated. The special trail [_Splits - ReferenceActivity](Features#splits-analysis) can be of use.
  * For tracks not recorded at the same time, Distance X-axis is normally more interesting.
  
  * Using trail [Splits](Features#split-analysis) is better for complete activities, to avoid subtle trail detection differences.
  * In general, it is interesting to "Zoom map to selection" when comparing data sources. [Ctrl-a shortcut](Features#result-list)

### GPS point to device distance difference ###
Some background: [Device](Features#device).

  * Import the Distance track if not done. Previously, this required that the activity is imported twice, the second time updating the speed/distance. Tips: ST stores a copy of the imported activity, including the distance track: [User Specific Settings and Data](http://www.zonefivesoftware.com/sporttracks/forums/viewtopic.php?p=35922#p35922)
  * Select the Device->Diff Distance Graph
  * Select the "interesting" parts of the difference in the chart.

  * An [example](images/images/device_slow_diff.png) from a Garmin ForeRunner 305 for a slow section where the device seem to make a better job than post-processing the points, like ST does.

In addition, see [Ctrl-s shortcut](Features#result-list) to see the device readings (like Manual Calculations) for the result.

### Multiple Data Sources ###
Virtually every GPS will report a different distance for an activity. You can compare activities to find where on the track activities differs. In addition to distance, you can compare for instance heart rate, cadence and power.
The plugin has some specific features to support these comparisons.

Note: When comparing activities based on time, it is often better to base offset on DateTime than elapsed time. See [Ctrl-t shortcut](Features#result-list).

  * Select one of the activities.
  * Insert other activities [Shift-t shortcut](Features#result-list)
    * Set X-axis in chart to Time, as same datasources are best compared per time.
    * Set the results that overlaps the reference results to use the reference result pauses [Ctrl-Alt-t shortcut](Features#result-list). This makes it possible to compare results also when pauses differ. One example is to compare interval trainings, where one of the activities are using _Rest is Pause_ ['a' shortcut](Features#result-list) or list menu.
    * Set the results that overlaps the reference results to distance diff based on time-of-day [Shift-Ctrl-Alt-t shortcut](Features#result-list). Together with using the same pauses, the distance-diff-over-time is more accurate.

  * Add Diff-Distance graph [Differences](Features#differences) to show differences between the source.
  * Add other sources to see the tracks (but no difference implemented), for instance heart rate.
    Note: If you have hidden other than reference results, [Ctrl-r shortcut](Features#graph), activate them again.
  * If the tracks are out of sync, you can align them by dragging in the graph and using keyboard shortcut (Alt-o and Shift-Ctrl-o](Features#graph).


  * An [example](images/images/hr_diff.png) for HR diff where one of the devices seem to have too high readings in the end of the activity. Note that neither of the HR tracks can be trusted before 6 minutes (the warmup is not included in the displayed trail, so it is first about after 12 minutes that the devices start recording relative reliable data).

  * An [example](images/images/devices_diff.png) for the distance differences for two devices. The yellow device seem to have a overshot at the zoomed part. Note also that the yellow device distance increases slightly more than the green device in the end (but 30m is not a lot accumulated distance diff).

  * An [example](images/images/activity_summary.png) for 51 activities, differing from 4176m to 4276m (average 4208m). The activities with slightly different path has been removed from the results. The longest result were a combination of small detours aroung ice patches and bad GPS reception, giving a total of 1.5% over the average result. Most "long" results are slow, the distance is shorter for faster results (the wiggling GPS track has less effect). See also standard deviation [Ctrl-o shortcut](Features#result-list), to see the quality of the data.

### Separate Elevation Tracks ###
GPS elevation is normally inferior to barometric elevation. However, a barometric device like a bicycle computer may not have a GPS or a GPS that is not suitable for activities like running. The plugin can combine the information and present the results without changing the activities.

  * Import the two activities as separate activities. For example the primary "GPS activity" in My Activities and the "barometric activity" in My Friend's Activities.
  * Enable "Use Device Elevation for Calculations" [Shift-e shortcut](Features#result-list).
  * Enable "Insert Device Elevation from other activities" [Alt-e shortcut](Features#result-list). This will not work well if there are activities (from friends) not from the interesting activity. The workaround is to add the interesting as results if possible, for instance see [Shift-i shortcut](Features#result-list).
  * Possibly adjust the device elevation to elevation points. See [Barometric Elevation Adjustment](Tutorials#barometric-elevation-adjustment).
  * Possibly set offset mode ['a' shortcut](Features#graph), if the device elevation is off (barometric elevation often is).
  * Select the trail and activities.
  * Possibly select the results with device elevation tracks, to analyze them further with [Ctrl-e shortcut](Features#result-list), maybe delete other results with [Shift-DEL](Features#result-list).

### Barometric Elevation Adjustment ###
The plugin can adjust barometric elevation tracks to compensate for elevation offset and drift. See also [Elevation Points](Features#elevation-points). The changes is for display only.

  * Set elevation for at least one trail point matching an activity.
    * The best result is normally achieved if the first and last activity part only matches. An exception is if the pressure suddenly changes during the activity, then multiple elevation points may help.
    * The trail point elevation can be set for any trail point that matches the activity, not necessarily for a trail matching the activity. However, if a trail matches the activity, these points only are used. So if you have several activities starting at for instance "Home", it is enough to set elevation for one point in one trail.
  * Set elevation for a trail point by editing a trail, click the elevation field for the trail point to set, set the elevation (possibly specify unit), press TAB, save trail.
  * If the activity do not have a separate elevation track (not added by all ST importers), you must configure the device name in the plugin settings.
  * Configure the elevation adjustment with the [Shift-Ctrl-e shortcut](Features#).
  * Select the device elevation chart. If the device does not have an elevation track, the plugin will use the GPS track.

### Apply Device Elevation to Activity ###
The device elevation track as displayed can be applied to the Activity related to the result. The "complete" elevation track is used, not just the result, but there is no guarantee that the track covers the complete activity.
The plugin adjusts the elevation in the GPS track so the information is used by default in all of SportTracks.

  * To apply the device elevation track as displayed but ealso using parts of the elevation track that are not displayed, use [Alt-f shortcut](Features#result-list).
  * The feature can automatically adjust the elevation at import for barometric devices. Activate the feature in the plugin settings.

### Trail to filter, see Splits ###
The plugin can be used to filter activities, but display complete activities.

  * See [Limit Activities](Features#limit-activities) to limit the selection of activities.
  * Select Splits trail to see the complete activity.

### Grade Adjusted Pace Course ###
The plugin can create a track with the pace adjusted to the grade. See [Grade Adjusted Pace](Features#grade-adjusted-pace). This can be used to get a course that can be used for pacing in a hilly course.

  * Get a track for the activity, preferably one with a barometric elevation.
  * Set the time on the track.
    * If the activity has no Distance track, go to Summary page, set manual calculation, set the activity time.
    * If the activity has a Distance track, select Edit->Data Tracks, Data track "Distance". Export the Distance track. Remove all but the first, second and last line. Change Seconds column on the last line to the desired time.
  * Set time on GPS points, use [MiscPlugin](/gerhardol/sporttracks-miscplugin/wiki/MiscPlugin#settimegps).
  * [Optional](Optional) It is possible to set a split time, if you for instance want to have a negative split (first half faster than second), see [Reference Diff](Features#reference-diff).
  * Select Trails Activity Page, Splits or Reference Activity trail, _Edit_ button. See [export a trail to an activity](Features#trail-import-export).

## Dot-Racing ##
Trails has no real dot-racing feature, but can show the position when comparing activities.
  * Select activities and Trail.
  * Select the interesting results _and_ the Summary result.
  * View activities over time.
  * Set options, for instance [Trailpoint Synchronization](Features#trailpoint-synchronization) and [Zoom to Selection with Ctrl-z](Features#result-list)
  * select on the Summary line to see the position on the map.
  
## 920XT Example ##

### Background ###
I got a Garmin ForeRunner 920XT and was not too impressed by the distance calculations. The device functionality is good, but the position seem hard filtered to give distance calculations close to ideal in good conditions. On trails and in worse weather conditions. The distance calculation always seem to be short compared to the Garmin 305, but that is not necessarily an error. What seem worse is that variation was relative big.

### Setup ###
So I set out to test the accuracy with 4 devices:
  * Garmin 920XT. Firmware both 5.20 and 6.10, Glonass on, 4 activities with Smart recording and 3 with per second recording on (should only affect GPS distance, not Garmin calculations.) Worn on left arm.
  * GlobalSat 625XT. SirfStar IV based with high position accuracy, but less good filtering (and general software). Worn on left arm.
  * Garmin ForeRunner 305. Failing battery, could not record all laps, not record at all for last two activities. All results are not fair to the 305 due to limited soak time. Worn on right arm.
  * Sony Xperia Z3 with IpBike. Per second recording without enough filtering (a basic GPS filter improves the accuracy). The device was worn in the windbreaker pocket, less ideal than the arm. Included as a reference, but not intended as a pure sports device.
  
I have done some tests on various trails, but there are too many factors to take in to account comparing. The reported tests was done on a trail "Femman" in Skatås, Göteborg, Sweden. The trail has been controlled measured by a federation official with a measurement wheel to [4763m](http://www.jogg.se/Forum/Trad.aspx?subid=10334). I have also seen 4820m and 4845m reported as an official result (the 4845m is posted in the trail centre). The exact length is not really the point here, it is the variation.

Recording was done on 7 occasions with 5 times on a 4763m track. The GPS was locked for a couple of minutes on the 920XT so other devices was able to be stable too. The (running) transportation to/from the start were recorded as separate activities. The exception is the 305, that got a lock, then was turned off before starting recording atthe trail again (so less time to stabilze, this can be seen in the activities).

In each recording the lap times were marked with a lap on the 920XT, pauses were set on the 920XT. The other devices mostly had a free running timer, some including the transportation and pauses. (I did an attempt to put laps on the kilometer postings a few times too, but the lap markingss were not exact enough.)
The 920XT activities were imported as My Activities, the other as My Friend's Activities.

The trail is mostly sidelined with a mix of spruce and birches. No leaves, no dense cover. Weather mostly cloudy but no rain, relative similar. A hand edited trail available (after separating start/stop 10m, the distance in ST is 4,76 km, Garmin Connect 4.74 km):  
 https://connect.garmin.com/modern/activity/994905511

There is a Garmin Connect Segment [5:an Från Klockan medsols](https://connect.garmin.com/modern/segment/69CCE4DE36004B21A9B2EB97F9CC6C7B) for the trail. Note that only 16 of 35 laps (in 4 out of 7 activities) matches the trail at all. The segment length is listed as 4.74 km.

The Strava Segment [Skatås - 5:an](http://www.strava.com/segments/5098841) is measured as 4.8 km, about 25 m too short (there is a similar [Skatås - 5:an](http://www.strava.com/segments/8553030) where the start/end differ another 200m). Strava matches 30 of 35 laps for the 4.8 km as the start position for the segment is 15 m after the "watch". The 920XT has occasionally some additional positioning error and Strava do not pick up all activities (this is why the Split based analysis is more accurate). The 4.6 km segment matches all 35 laps.

### Hints ###
Some hints when working with the list:
  * A trail was created to identify the trail in question. The detection must not be perfect.
  * Possibly delete unwanted results by selecting and pressing Delete (or from context menu)
  * If analysing many or big results, see After setting up the trail, set map to None or some other service that is not caching using a browser (so no Google sevice). Google maps slows down performance considerably.
  * Select the remaining activities as results in trails, for instance by using the _Splits_ trail and Shift select them. Shift-Ctrl-g to get a popup to set the import source for the selected results.
  * Select all actities with the mouse or Ctrl-a.
  * You can save selected results with Shift-Alt-g, select the results again with Alt-g or if selection has changed, use Shift-Ctrl-Alt-g to reinsert the activities and results again.
  * Set _Standard deviation for Summary_ in the Trail menu (the triangle right of the trail selector) to show how much the results differs.

After import, the import sources were corrected, to simplify selecting later. (SportTracks does not set the import source when importing from files.) This canbe done in the plugin.
  * Add the _Activity - Import Source_ column in the result list
  * Double click the Import Source column to set the source for one activity, set it as Reference Result (Right click context menu)

Some manipulation after import to simplify comparing Splits. This is not necessary for comparing normal position based trails, just to use Splits to get a little more precise results.
A few split times that were incorrectly set were adjusted, some pauses and presentation were set as rest laps in the SportTracks Splits activity page and Trails Split Trail to find outliers. The number of laps were set to exactly 5 for each lap, also to simplify split-time based analysis.

The following measurement errors are expected:
  * Incorrect lap timing. Maximum a few meters. In one situation stop was pressed instead of lap, adjusted after, in another the 920XT was not lapped (but another device).
  * Two dimensional distance vs elevation. If the climb is 80m and all climb in one km and all downhill in another, the reported distance is 7m too short. Do not affect the variance though.
  * Different path taken when meeting/passing other runners. Cannot be many meters, the track was not crowded.
  * Soak time. A problem for the 305 due to the failing battery (including some 2011 runs to compare with). As the 920XT has no detailed GPS accuracy reporting, I cannot say how the 920XT was affected.
  
Other effects:
  * Weather - no rain but one activity had rain.
  * Device position: Left arm vs right arm vs pocket. (The 920XT and 625XT on the same arm though.)
  
### Analysis ###
Position based analysis
  * Select one of the activities to compare
  * Select the trail (may be automatically selected)
  * Insert similar activities with keyboard shortcut Ctrl-i or Context menu (right-click list) _Insert Activities - Category: My Activities: Running_.
  * Select activities with same time as the selected activities with Alt-t. This will also set the inserted results to use same pauses as the refererence results, see t related shortcuts. (As the 920XT GPS has its limits, let the inserted results use the time of position rather than the 920XT time that Shift-Alt-t would set).
  * Set _Use device distances_ in the Trail menu (the triangle right of the trail selector).
  * Select one of the 920XT results (see Import Source column to see which), press Ctrl-g to select all similar results. Ctrl-c (or context menu) to copy results). In this case, it is Distance and standard deviation that is interesting.
  * Repeat previous for all devices
  * Set _Use device distances_ to false and get results again.

Since the start/stop was marked with a manual lap, it is possible to make a time based analysis too. This improves the accuracy.
  * Select the activities to compare.
    * This can be done by selecting the limiting trail, inserting activities and limiting the selected activities to the results (context menu).
    * Another alternative is to select the activities in Reports view.
  * Select _Splits_ trail
  * Insert related activities with Alt-t
  * Since I am only interested in the complete lap, merge subresults by select last lap (5) for one of the results, then Shift-Ctrl-l.
  * To get the summary for all laps instead of activities, use Alt-s.
  * Get the summaries similar to above.

### Results ###
Distances in km, deviation in meters. Distances are calculated from device or from GPS track.
(a few older activities too, gives a fairer results for the 305).

Device | Total Laps | Splits, Device | Splits, GPS | Position, Device | Position, GPS
---|---|---|---|---|---|
[920XT](images/920xt_route.png) | 35 | 4,65 s53,3 | 4,66 s52,6 | 4,63 s55,2 | 4,66 s46,6
920XT, smart | 20 | 4,66 s52,2 | 4,66 s52,9 | 4,65 s48,8 | 4,66 s43,2
920XT, 1s | 15 | 4,65 s54,4 | 4,66 s51,9 | 4,60 s48,6 | 4,65 s50,5
920XT, 1s with 2s/10m filter | 15 | - | 4,64 s50,2
920XT, fw6.10 | 25 | 4,67 s49,7 | 4,67 s48,6
[GlobalSat 625XT](images/625xt_route.png), 3s | 35 | - | 4,88 s30,9 | - | 4,88 s31,9
Sony Z3 IpBike, 1s | 35 | 4,74 s65,0 | 4,84 s75,1 | 4,73 s63,4 | 4,84 s72,9
[Sony Z3 IpBike](images/z3_route.jpg), 1s with 2s/10m filter | 35 | - | 4,74 s64,6
[GF 305](images/305_route.jpg), smart | 16 | 4,79 s41,0 | 4,80 s40,2 | 4,79 s39,1 | 4,80 s39,9
GF 305, smart (older) | 12 | - | - | - | 4,75 s18,6
GlobalSat 625XT (older) | 12 | - | - | - | 4,85 s19,0

The difference between smart and per-second recording is as expected low, no significant difference. No difference was expected for Garmin calculations, smart should just be a filter to give GPS points similar to the internal calculations. (I therefore would have expected per-second GPS to be slightly higher than is like for the Sony Z3.) Both the 625XT and especially the Z3 would improve by a GPS filter.

For the activities at 2015-11-07, 2015-11-08 and 2015-11-15 laps were taken at km posts. The km passings are not exactly matching this trail (the second has no specific post, just estimated).  
The second leg has most turns and the 920 has most problems here, but the 920 has problems on other legs too.

Split | Count | Device | Splits, Device | Splits, GPS | Note
---|---|---|---|---|---
1 | 14 | [920XT](images/920xt/splits0.png) | 0,99 s15,9  | 0,99 s16,4 |
 | | [625XT](images/625xt/splits0.png) | - | 1,03 s4,9 |
 | | [Z3](images/z3/splits0.png) | 1,00 s18,2
2 | 14 | [920XT](images/920xt/splits1.png) | 0,96 s23,7  | 0,96 s24,1 | 
 | | [625XT](images/625xt/splits1.png) | - | 1,07 s7,8 |
 | | [Z3](images/z3/splits1.png) | 1,00 s44,0
3 | 14 | [920XT](images/920xt/splits2.png) | 0,93 s11,8  | 0,94 s21,9 |
 | | [625XT](images/625xt/splits2.png) | - | 1,03 s4,9 |
 | | [Z3](images/z3/splits2.png) | 0,93 s25,9
4 | 13 | [920XT](images/920xt/splits3.png) | 0,88 s20,4  | 0,89 s21,2 | 
 | | [625XT](images/625xt/splits3.png) | - | 0,93 s6,0 |
 | | [Z3](images/z3/splits3.png) | 0,91 s26,2
5 | 14 | [920XT](images/920xt/splits4.png) | 0,90 s10,5 | 0,90 s8,8 | Centre of position is off
 | | [625XT](images/625xt/splits4.png) | - | 0,92 s6,5 |
 | | [Z3](images/z3/splits4.png) | 0,90 s18,9
 
Individual 920XT results, just _Splits_.
The 6.10 firmware is a little better than 5.20, both decreased variance and distance calculation closer to expected.

Date | GPS Points | Firmware | Device | GPS 
---|---|---|---|---
2015-10-25 | 1680 | 5.20 | 4,63 s44,6 | 4,63 s42,4
[2015-11-01](https://connect.garmin.com/modern/activity/944345235) | 8099 | 5.20 | 4,60 s38,4 | 4,61 s37,2
[2015-11-07](https://connect.garmin.com/modern/activity/949803707) | 1647 | 6.10 | 4,67 s80,3 | 4,67 s80,5
[2015-11-08](https://connect.garmin.com/modern/activity/951093589) | 8298 | 6.10 | 4,70 s30,7 | 4,70 s24,3
[2015-11-15](https://connect.garmin.com/modern/activity/957753937) | 8084 | 6.10 | 4,64 s42,0 | 4,65 s43,2
[2015-11-22](https://connect.garmin.com/modern/activity/963777604) | 1642 | 6.10 | 4,68 s7,4 | 4,69 s6,9
[2015-11-28](https://connect.garmin.com/modern/activity/969153591) | 1597 | 6.10 | 4,65 s29,8 | 4,66 s29,1

On the route, the 920XT track has some other inaccuracy indications:
  * The track points are in a quite wide "band", normally about 30 m, see linls above for more information. The 625XT has less wide band, but no dramatical differences.
  * There are some parts of tracks that are really of the taken path for the 920XT (that does not make much error actually).
  * The [920XT](images/920xt_corner1.png) cuts corners. The center of registered trails are 15m from the taken path. This is more visible on the [outdoor](images/920xt_corner2.png) map. Another way is to see where the [920xt differs to the 625](images/920xt_to_625_151128.jpg). The loss of distance is quite consistent lap to lap, mostly where the trail has corners.
  * The lap point was clocked with a meter or so difference. On the map, the [920XT lap point](images/920xt_mainlap.jpg) diff is about 50m. The [625XT](images/625xt_mainlap.jpg) (and other) has a difference of about 15m.
  * The difference for the [4th autolap](images/920xt_autolap4.jpg) is another way to view the inaccuracy. There are over 200m from first to last autolap (for the 4*5 laps whare I used autolaps). As the laps differs from 4.54 km to 4.76 km, the difference is not strange. That corresponds to 0:15 /km. Only used "pure" autolap for 2 [625XT](images/625xt_autolap4-2.jpg) activities (25m difference), the same activities for [920XT](images/920xt_autolap4-2.jpg) ("only" 60m there).
  * When running steady in about 5:45 min/km, the 920XT could display the pace at 12 min/km, then 7 min/km, then 4 min/km. Much worse than I have seen on the 305.

920XT distance calculations is shorter than expected. The distance is at least 2% (average 100m in less than 5 km) too short, where the 305 is close to ideal. (The 625XT and Z3 calculates too long distances.) The actual difference is of minor interest to me, it is the variability that is the issue.

The 920XT has its merits but it comes with a premimum price with a relative poor GPS. It is made worse by the SW that desparately tries to compensate to the shortcomings. The SW makes a relative good work when weather is good, the taken path is straight and not covered.
