These are the ones you'll probably use the most. Once set, they will always be set for the dates matching the given ruleset. Recurrences can be repeated on a daily, weekly or monthly basis.
## Basic Syntax
`maintenance[<[timezone]>|<recurrence>|<weekday>|<dates>|<months>|<[description]>]`

Values in brackets are optional, the rest needs to be there.
<table><tbody><tr><th>Column</th><th>Description</th></tr>
<tr><th>timezone</th><td>This is the timezone that will be applied to the maintenance window. When omitted, the default timezone will be used. You can use any IANA formatted timezone here. A list of all timezones can be found under <a href="http://php.net/manual/en/timezones.php" rel="nofollow" target="_blank">http://php.net/manual/en/timezones.php</a></td></tr>
<tr><th>recurrence</th><td>This defines the frequency of the maintenance window. For example every first Monday, the last Sunday or every second friday. Note that some combinations, e.g. the 5th Friday in February don't make much sense as they practically never happen.  The format looks like this:<br><br>[daily|weekly|monthly]-[interval]-[dd/mm/YYYY]<br><br>Daily, Weekly, and Monthly are the frequencies. Interval is a numeric value, determining which occurrence of the rule you want the rule to match. The date is any date in the past or future, allowing you to make maintenance windows only match after a certain date. See examples below.</td></tr>
<tr><th>weekday</th><td>Represents the days of the week. You can combine them via comma,<br>e.g. mo,tu,fr. You can also use <strong>all</strong> for the rule to apply to all weekdays.<br><br>If you preceed them with numbers 1-5 combined with a monthly recurrence rule, it will match the nᵗʰ day of the week. Positive numbers start from the beginning, negative from the end of the interval. See examples below fore a more detailed description.<br><br>Allowed values are <strong>all, mo, tu, ,we th, fr, sa,</strong> and <strong>su</strong></td></tr>
<tr><th>date</th><td>The days of the month the rules apply to. You could do 1,2,3 for the first three days of the month or -1,-2 for the rule to match the last and penultimate days of the month. <strong>all</strong> can be used as well here.<br><br>Allowed values are <strong>all</strong> and integers from <strong>1</strong> to <strong>31</strong></td></tr>
<tr><th>month</th><td>These resemble the months. The rules will only apply to these months, e.g. the last Sunday in December.<br><br>Allowed values are <strong>all</strong> and integers from <strong>1</strong> to <strong>12</strong></td></tr>
<tr><th>start time</th><td>The start time of the maintenance window in 24h format, e.g. 23:00</td></tr>
<tr><th>end time</th><td>The end time of the maintenance window in 24h format, e.g. 23:30</td></tr>
<tr><th>description</th><td>A description of the maintenance window. It will show up in the report and help to keep track of them</td></tr>
</tbody></table>

## Example Definitions
#### Definition
`maintenance[daily-3-9/06/2017|all|all|all|23:00|23:30|SLA Window]`

<table><tbody><tr><th>Recurrence</th><th>Weekdays</th><th>Dates</th><th>Months</th><th>Start</th><th>End</th><th>Description</th></tr>
<tr><td>daily-3-9/06/2017</td><td>all</td><td>all</td><td>all</td><td>23:00</td><td>23:30</td><td>SLA Window</td></tr>
</tbody></table>

##### Translates into
> Every 3 days at 23h at minute 0, starting from 6/9/17, 11:00 PM
***
#### Definition
`maintenance[weekly-2-20/06/2017|mo,tu,we,th,fr|all|all|20:00|22:00|Maintenance Window]`

<table><tbody><tr><th>Recurrence</th><th>Weekdays</th><th>Dates</th><th>Months</th><th>Start</th><th>End</th><th>Description</th></tr>
<tr><td>weekly-2-20/06/2017</td><td>mo,tu,we,th,fr</td><td>all</td><td>all</td><td>20:00</td><td>22:00</td><td>Maintenance Window</td></tr>
</tbody></table>

##### Translates into
> Every other week on Monday, Tuesday, Wednesday, Thursday and Friday at 20h at minute 0, starting from 6/20/17, 8:00 PM
***
#### Definition
`maintenance[monthly-1-20/06/2017|1mo,2tu,-1fr|all|all|20:00|22:00|New Window]`

<table><tbody><tr><th>Recurrence</th><th>Weekdays</th><th>Dates</th><th>Months</th><th>Start</th><th>End</th><th>Description</th></tr>
<tr><td>monthly-1-20/06/2017</td><td>1mo,2tu,-1fr</td><td>all</td><td>all</td><td>20:00</td><td>22:00</td><td>Maintenance Window</td></tr>
</tbody></table>

##### Translates into
> Monthly on the first Monday, the second Tuesday, and the last Friday of the month at 20h at minute 0, starting from 6/20/17, 8:00 PM

## Remarks
- You'll need to configure a start date, otherwise the repetition rule won't be accurate
- nᵗʰ day of the week configurations only work with the **monthly** frequency
- yearly can also be used, but has not been tested

