This maintenance window type can either span across two days or two dates, depending on the setup. Spanning across multiple dates is simply achieved by adding the end date to the definition. If the end time of the definition is smaller than the start time, it will leak into the next day until it ends, see examples for a better explanation of it. While you can set them up within PRTG, only this way they'll show up in the maintenance report. 

## Basic Syntax
`maintenance[<[timezone]>|<start date>|[<end date>]|start|end|<[description]>]`

Values in brackets are optional, the rest needs to be there.
## Syntax Explanation
<table><tbody><tr><th>Column</th><th>Description</th></tr>
<tr><th>timezone</th><td>This is the timezone that will be applied to the maintenance window. When omitted, the default timezone will be used.</td></tr>
<tr><th>start date</th><td>The start date in the format dd/mm/YYYY</td></tr>
<tr><th>end date</th><td>The end date of the maintenance Window in the format dd/mm/YYYY</td></tr>
<tr><th>start time</th><td>The start time of the maintenance window in 24h format, e.g. 23:00</td></tr>
<tr><th>end time</th><td>The end time of the maintenance window in 24h format, e.g. 23:30</td></tr>
<tr><th>description</th><td>A description of the maintenance window. It will show up in the report and help to keep track of them</td></tr>
</tbody></table>

## Example Definitions
#### Definition
`maintenance[20/06/2017|20:00|22:00|Maintenance Window]`

<table><tbody><tr><th>Start Date</th><th>Start</th><th>End</th><th>Description</th></tr>
<tr><td>20/06/2017</td><td>20:00</td><td>22:00</td><td>Maintenance Window</td></tr>
</tbody></table>

#### Translates into
> On the 20th of June 2017, from 8pm to 10pm
***
#### Definition
`maintenance[20/06/2017|20:00|1:30|Maintenance Window]`

<table><tbody><tr><th>Start Date</th><th>End Date</th><th>Start</th><th>End</th><th>Description</th></tr>
<tr><td>20/06/2017</td><td>23/06/2017</td><td>20:00</td><td>1:30</td><td>Maintenance Window</td></tr>
</tbody></table>

#### Translates into
> From June 20th, 8pm to June 21st, 1:30am
***
#### Definition
`maintenance[20/06/2017|23/06/2017|20:00|1:30|Maintenance Window]`

<table><tbody><tr><th>Start Date</th><th>End Date</th><th>Start</th><th>End</th><th>Description</th></tr>
<tr><td>20/06/2017</td><td>23/06/2017</td><td>20:00</td><td>1:30</td><td>Maintenance Window</td></tr>
</tbody></table>

#### Translates into
> From June 20th, 8pm to June 23rd, 1:30am
***