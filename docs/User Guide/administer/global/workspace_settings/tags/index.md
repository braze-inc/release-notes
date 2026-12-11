# Managing tags

> You can manage the tags you use across campaigns, Canvases, and segments from a central location. To rename, remove, or add tags, go to **Settings** > **Tag Management**.

To learn how to add tags to campaigns, Canvases, segments, and custom data, see [Tags](https://www.braze.com/docs/user_guide/messaging/governance/tags).

## Nesting tags

To further organize your tags, you can nest them under a parent tag. For example, you can keep all holiday tags nested under a parent `Holidays` tag, or all tags related to a stage of your marketing funnel under a parent `Funnel` tag.

- **Nest a new tag:** Create a tag, select **Nest Tag Under**, and choose which existing tag to nest your new tag under.
- **Nest an existing tag:** Go to the **Tag Management** page, hover over a row with your tag, and select **<i class="fas fa-pencil-alt"></i>Edit**. Then, select **Nest Tag Under** and choose the parent tag.

### Parent tag is in use but missing from **Nest Tag Under**

When a parent tag is applied in the dashboard but does not appear in the **Nest Tag Under** dropdown while you create a new tag, re-create the parent as a standalone tag so it becomes searchable in the list. This behavior is expected when the parent exists only as a nested dependency elsewhere in your workspace.

![The new tag dialog with the Nest Tag Under option selected.](https://www.braze.com/docs/assets/img_archive/tag_nested.png?6db0b2c61c5bc8c365ea327f23dfbc37){: style="max-width:70%;" }

## Best practices {#tags-best-practices}

Use tags to organize your campaigns, Canvases, and segments by business objectives, funnel stages, regions, and more.

The following table shows example tags that an eCommerce app might find useful:

<style>
table td {
    word-break: break-word;
}
</style>


<table aria-label="Best practices #tags-best-practices">
  <caption>Best practices</caption>
<thead>
  <tr>
    <th>Funnel</th>
    <th>Business Objectives</th>
    <th>Regional</th>
    <th>Campaigns</th>
    <th>Holidays</th>
    <th>Transactions</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>On-boarding<br>Re-engagement<br>Loyal<br>PowerUser<br>Churn<br>Lost</td>
    <td>HighSpender<br>ActiveUser<br>NewUsers<br>FacebookAttribution<br>FirstAction</td>
    <td>UnitedStates<br>Northeast<br>Midwest<br>South<br>West<br>LATAM<br>AP<br>WesternEurope<br>MiddleEast</td>
    <td>Sales<br>Coupons<br>Events</td>
    <td>MLK<br>SuperBowl<br>PiDay<br>StPatricksDay<br>MarchMadness<br>Easter<br>Passover<br>MothersDay<br>MemorialDay<br>FathersDay<br>FourthJuly<br>LaborDay<br>VeteransDay<br>ColumbusDay<br>PresidentsDay<br>Halloween<br>RoshHashanah<br>Thanksgiving<br>Christmas<br>Hanukkah<br>NewYears</td>
    <td>Transactional<br>Notification<br>ConnectedActionTaken</td>
  </tr>
</tbody>
</table>

## Use cases

The following are common use cases for using tags to manage your messaging lifecycle.




### Throttling

Limit how often your customers receive campaigns of a certain type. For example, you could set the following filters to limit the frequency of promotional campaigns:

`Last received campaign` with tag `Promo` more than 5 days ago 
<br>`OR`<br>
`Has not received campaign` with tag `Promo`

**Note:**


Tag filters evaluate at most 200 campaigns and Canvases per tag. If more than 200 active campaigns and Canvases share a tag, users can receive more messages than this rule intends.






### Reporting

Set up an Engagement Report to monitor the volume of all campaigns with a certain tag. For example, if you want to monitor all of your push campaigns, you could add a tag like `Push Reporting` to those campaigns, then set up an [Engagement Report](https://www.braze.com/docs/user_guide/analytics/reports/engagement_reports#automatically-select-campaigns-or-canvases) to send you a report of those tagged campaigns every day.



