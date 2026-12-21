# syncWithProgress deeplink interaction method

Restarts photo uploads and report downloads while displaying the sync progress on the screen in the Ailet app.

### Call Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `method` | Yes | Method name: `syncWithProgress`|
| `login` | Yes | User login |
| `password` | Yes | User password |
| `user_id` | Yes if sign-in uses an external ID | External user ID |
| `store_id` | No | Store ID |
| `visit_id` | No  | Visit ID |
| `task_id` | No | Task ID |
| `back_url_scheme` | Yes| Your app URL scheme |

### Return

The method passes the following data back to the client app via `back_url_scheme`:

| Field | Description |
| --- | --- |
| `sync_state` | Synchronization status in text format — same as in other deeplink methods.<br>The following values are used in this case:<br><br>`IR_RESULT_OK` — 100% of the data has been successfully synchronized.<br>`IR_RESULT_INPROGRESS` — synchronization is in progress.<br>`IR_ERROR_NO_INET` — there is no internet connection when the method is called and data is waiting to be synced. |
| `sync_state_code` | Synchronization status as an `Int` — same as in other deeplink methods.<br>The following values are used in this case:<br><br>`1` — 100% of the data has been successfully synchronized.<br>`16` — synchronization is in progress.<br>`6` — internet connection error. |
| `photos_sent` | Statistics on successfully sent photos.<br><br>`completed`: number of successfully sent and already recognized photos. Deleted photos are not included in the statistics.<br>`total`: all photos except deleted ones. |
| `photo_reports_received` | Statistics on successfully recognized photos (a report has been received).<br><br>`completed`: number of recognized photos. Deleted photos are not included in the statistics.<br>`total`: all photos except deleted ones. |
| `visit_reports_received` | Statistics on successfully received visit reports.<br><br>`completed`: number of visits for which a report has been received. Visits with no non-deleted photos are not counted.<br>`total`: number of visits that have non-deleted photos. |
| `miss_reasons_sent` | Statistics on sent out-of-stock reasons.<br><br>`completed`: number of products across all visits that have a specified and sent out-of-stock reason.<br>`total`: number of products across all visits that have a specified out-of-stock reason.<br>`visits_count`: number of visits with these reasons. |
| `task_anket_sent` | Statistics on sent task questionnaires.<br><br>Tasks are counted if at least one answer is provided for a free-form question, or an option is selected for a multiple-choice question.<br><br>`completed`: number of tasks from the subset above for which the answer to every filled-in question has been sent.<br>`total`: total number of tasks matching the logic described above.<br>`visits_count`: number of visits with these tasks. |

**Example**
```json
{
  "sync_state": "IR_RESULT_INPROGRESS",
  "sync_state_code": 16,
  "photos_sent": {
    "completed": 12,
    "total": 20
  },
  "photo_reports_received": {
    "completed": 8,
    "total": 20
  },
  "visit_reports_received": {
    "completed": 3,
    "total": 5
  },
  "miss_reasons_sent": {
    "completed": 4,
    "total": 6,
    "visits_count": 2
  },
  "task_anket_sent": {
    "completed": 10,
    "total": 10,
    "visits_count": 3
  }
}
```
