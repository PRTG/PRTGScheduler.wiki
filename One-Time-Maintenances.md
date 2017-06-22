This maintenance window type can either span across two days or two dates, depending on the setup. Spanning across multiple dates is simply achieved by adding the end date to the definition. If the end time of the definition is smaller than the start time, it will leak into the next day until it ends, see examples for a better explanation of it.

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

