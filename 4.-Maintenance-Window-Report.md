The PRTG Scheduler will automatically add a new menu entry **Maintenance Windows** <br />to Reports | Configuration Reports. It will contain a list of every maintenance window configured including the next installment of the definition. The dates and times are automatically converted to the time zone of the browser, i.e. they should match the user's actual PRTG timezone.
The report will be divided into Sensors, Devices, and Groups.

A typical report will look like this: 
***
## Sensors
<table class="table hoverable" style="width: auto;">
<thead>
<tr>
<th>Name</th><th>Group</th><th>Probe</th><th valign="top" width="400px" colspan="3">Next Maintenance</th><th width="150">Next Start</th><th>Next End</th><th>Duration</th></tr>
</thead>
<tbody>
<tr>
<td valign="top" rowspan="7"><a href="sensor.htm?id=19197">PRTG Object</a><br><a href="/device.htm?id=40">Localhost</a></td><td valign="top" rowspan="7"><a href="">Local Probe</a></td><td valign="top" rowspan="7"><a href="">Local Probe</a></td><td valign="top" colspan="3">Reinstallation</td><td valign="top" data-timestamp="1506772800" class="timestamp">30.9.2017, 14:00</td><td valign="top" data-timestamp="1506778200" class="timestamp">30.9.2017, 15:30</td><td valign="top">1 Hour(s), 30 Minute(s)</td></tr>
<tr>
<td colspan="3"><b>Description</b></td><td><b>Next Start</b></td><td><b>Next End</b></td><td><b>Duration</b></td></tr>
<tr>
<td title="" colspan="3"><span class="label label-default">[Europe/Berlin]</span> <span class="label label-default">[Once]</span> Reinstallation<br></td><td data-timestamp="1506772800" class="timestamp">30.9.2017, 14:00</td><td data-timestamp="1506778200" class="timestamp">30.9.2017, 15:30</td><td>1 Hour(s), 30 Minute(s)</td></tr>
<tr>
<td title="" colspan="3"><span class="label label-default">[Europe/Berlin]</span> <span class="label label-default">[Once]</span> Server Decommission<br></td><td data-timestamp="1506718800" class="timestamp">29.9.2017, 23:00</td><td data-timestamp="1506727800" class="timestamp">30.9.2017, 01:30</td><td>2 Hour(s), 30 Minute(s)</td></tr>
<tr>
<td title="Monthly on the last Sunday of the month at 23h at minute 0, starting from 6/9/17, 11:00 PM, forever" colspan="3"><span class="label label-default">[Europe/Berlin]</span> <span class="label label-default">[Recurring]</span> Server Maintenance - Updates<br></td><td data-timestamp="1498424400" class="timestamp">25.6.2017, 23:00</td><td data-timestamp="1498426200" class="timestamp">25.6.2017, 23:30</td><td>30 Minute(s)</td></tr>
<tr>
<td title="Every other week on Saturday and Sunday at 23h at minute 0, starting from 6/9/17, 11:00 PM, forever" colspan="3"><span class="label label-default">[Europe/Berlin]</span> <span class="label label-default">[Recurring]</span> Weekend Maintenance<br></td><td data-timestamp="1498338000" class="timestamp">24.6.2017, 23:00</td><td data-timestamp="1498339800" class="timestamp">24.6.2017, 23:30</td><td>30 Minute(s)</td></tr>
<tr>
<td title="Every 3 days at 23h at minute 0, starting from 6/9/17, 11:00 PM, forever" colspan="3"><span class="label label-default">[Europe/Berlin]</span> <span class="label label-default">[Recurring]</span> SLA Window<br></td><td data-timestamp="1498078800" class="timestamp">21.6.2017, 23:00</td><td data-timestamp="1498080600" class="timestamp">21.6.2017, 23:30</td><td>30 Minute(s)</td></tr>
</tbody>
</table>

## Devices
<table class="table hoverable" style="width: auto;">
<thead>
<tr>
<th>Name</th><th>Group</th><th>Probe</th><th valign="top" width="400px" colspan="3">Next Maintenance</th><th width="150">Next Start</th><th>Next End</th><th>Duration</th></tr>
</thead>
<tbody>
<tr>
<td valign="top" rowspan="3"><a href="device.htm?id=40">Localhost</a></td><td valign="top" rowspan="3"><a href="">Local Probe</a></td><td valign="top" rowspan="3"><a href="">Local Probe</a></td><td valign="top" colspan="3">Maintenance Window</td><td valign="top" data-timestamp="1498068000" class="timestamp">21.6.2017, 20:00</td><td valign="top" data-timestamp="1498075200" class="timestamp">21.6.2017, 22:00</td><td valign="top">2 Hour(s)</td></tr>
<tr>
<td colspan="3"><b>Description</b></td><td><b>Next Start</b></td><td><b>Next End</b></td><td><b>Duration</b></td></tr>
<tr>
<td title="Monthly on the first Monday, the second Tuesday, the third Wednesday, the penultimate Thursday and the last Friday of the month at 20h at minute 0, starting from 6/20/17, 8:00 PM, forever" colspan="3"><span class="label label-default">[Europe/Berlin]</span> <span class="label label-default">[Recurring]</span> Maintenance Window<br></td><td data-timestamp="1498068000" class="timestamp">21.6.2017, 20:00</td><td data-timestamp="1498075200" class="timestamp">21.6.2017, 22:00</td><td>2 Hour(s)</td></tr>
<tr>
<td valign="top" rowspan="3"><a href="device.htm?id=19195">Device</a></td><td valign="top" rowspan="3"><a href="">Testgruppe</a></td><td valign="top" rowspan="3"><a href="">Local Probe</a></td><td valign="top" colspan="3">Tape Changes</td><td valign="top" data-timestamp="1502287200" class="timestamp">9.8.2017, 16:00</td><td valign="top" data-timestamp="1502289000" class="timestamp">9.8.2017, 16:30</td><td valign="top">30 Minute(s)</td></tr>
<tr>
<td colspan="3"><b>Description</b></td><td><b>Next Start</b></td><td><b>Next End</b></td><td><b>Duration</b></td></tr>
<tr>
<td title="Every 2 months at 23h at minute 0, starting from 6/9/17, 11:00 PM, forever" colspan="3"><span class="label label-default">[Asia/Tokyo]</span> <span class="label label-default">[Recurring]</span> Tape Change<br></td><td data-timestamp="1502287200" class="timestamp">9.8.2017, 16:00</td><td data-timestamp="1502289000" class="timestamp">9.8.2017, 16:30</td><td>30 Minute(s)</td></tr>
</tbody>
</table>

## Groups
<table class="table hoverable" style="width: auto;">
<thead>
<tr>
<th>Name</th><th>Group</th><th>Probe</th><th valign="top" width="400px" colspan="3">Next Maintenance</th><th width="150">Next Start</th><th>Next End</th><th>Duration</th></tr>
</thead>
<tbody>
<tr>
<td valign="top" rowspan="3"><a href="group.htm?id=19194">Testgruppe</a></td><td valign="top" rowspan="3"><a href=""></a></td><td valign="top" rowspan="3"><a href=""><sub>Local Probe</sub></a></td><td valign="top" colspan="3">Moving to new rack</td><td valign="top" data-timestamp="1502287200" class="timestamp">9.8.2017, 16:00</td><td valign="top" data-timestamp="1502289000" class="timestamp">9.8.2017, 16:30</td><td valign="top">30 Minute(s)</td></tr>
<tr>
<td colspan="3"><b>Description</b></td><td><b>Next Start</b></td><td><b>Next End</b></td><td><b>Duration</b></td></tr>
<tr>
<td title="Every 2 months at 23h at minute 0, starting from 6/9/17, 11:00 PM, forever" colspan="3"><span class="label label-default">[Asia/Tokyo]</span> <span class="label label-default">[<help="Hello">Recurring</help>]</span> Moving to new rack<br></td><td data-timestamp="1502287200" class="timestamp">9.8.2017, 16:00</td><td data-timestamp="1502289000" class="timestamp">9.8.2017, 16:30</td><td>30 Minute(s)</td></tr>
</tbody>
</table>

***

Note that the actual report also includes the object ID - it has just been removed from the above for better readability.
When hovering over reccurence descriptions, it will also show the readable version of the RRule:

![Readable RRule in a report](https://github.com/PaesslerAG/PRTGScheduler/raw/master/screens/rrule_readable_config_report.png)

The reports will also be translated according to the language setting.