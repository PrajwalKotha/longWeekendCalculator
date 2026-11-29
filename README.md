# longWeekendCalculator

A Mule 4 API and web page that take a company holiday list and work out, month by month, the longest run of
consecutive days off you can get by bridging weekends and holidays with your leaves.

## Run it

Needs JDK 17, Maven and a Mule 4.9+ runtime.

```
mvn clean package -DskipTests
```

Copy `target/logestholidays-2.0.0-mule-application.jar` into the runtime's `apps` folder and open
<http://localhost:8082/>. In VS Code, `Ctrl+Shift+B` does the build, the copy and the runtime start.
`mvn clean test` runs the MUnit suite.

The port is the `http.port` property (default 8082; CloudHub sets it for you).

## The web page

`GET /` serves `src/main/resources/web/index.html`. Choose a CSV file or paste the holiday table, give the year,
your casual and sick leave balance, how many leaves you want to use on one break, and how many optional holidays
you may take. Each month's card draws every equally long break day by day. "Month to show" narrows the page to one
month in full, with just the day count of every month listed below it; that filter is in the page only, the API
always returns all twelve months.

The page is a single file and also works on a static host with no Mule runtime behind it: when the API does not
answer it computes the same plan in the browser. The Mule flow is the reference; the script in the page mirrors it.

## The API

```
POST /api/long-weekends?year=&casual=&sick=&use=&optional=
Content-Type: text/csv
```

| Parameter  | Meaning                                                             | Default            |
|------------|---------------------------------------------------------------------|--------------------|
| `casual`   | Casual leaves you have (0-30)                                       | 0                  |
| `sick`     | Sick leaves you have (0-30)                                         | 0                  |
| `use`      | Most leaves one break may spend (0-60); casual first, then sick     | the whole balance  |
| `optional` | How many of the list's optional holidays you may take (0-30)        | 0                  |
| `year`     | Year of the list, when its dates carry no year                      | none               |

The body is the holiday list, comma- or tab-separated, with a header row, in either layout:

```
date,name,type
2023-01-26,Republic Day,FIXED
2023-04-14,Dr Ambedkar Jayanti,OPTIONAL
```

```
S No,Month,Date,Day,Festival
1,January,26,Thursday,Republic Day
2,May,1,Monday,May Day
```

In the second layout (an HR calendar table, which can be pasted straight from a mail or web page) the year comes
from `year`. `Day` is optional; when present it is checked against the calendar, which catches a wrong year.
`type` is optional in both layouts and defaults to `FIXED`.

```
curl -X POST -H "Content-Type: text/csv" --data-binary @src/test/resources/holidays-2023.csv \
  "http://localhost:8082/api/long-weekends?casual=12&sick=6&use=2&optional=2"
```

Response (one entry per month, trimmed here):

```json
{
  "year": 2023,
  "casualLeaves": 12,
  "sickLeaves": 6,
  "leavesToUse": 2,
  "optionalHolidays": 2,
  "months": [
    {
      "month": 1,
      "name": "January",
      "best": {
        "daysOff": 9,
        "from": "2023-01-21",
        "to": "2023-01-29",
        "casualLeaves": 2,
        "sickLeaves": 0,
        "optionalHolidays": 2,
        "days": [
          { "date": "2023-01-21", "day": "Sat", "type": "weekend" },
          { "date": "2023-01-23", "day": "Mon", "type": "optional", "name": "Netaji's Birthday" },
          { "date": "2023-01-24", "day": "Tue", "type": "casual" },
          { "date": "2023-01-26", "day": "Thu", "type": "fixed", "name": "Republic Day" }
        ],
        "alternatives": []
      },
      "withoutLeave": { "daysOff": 2, "from": "2023-01-07", "to": "2023-01-08", "days": [], "alternatives": [] }
    }
  ]
}
```

A bad request gets `400` with `{ "errors": ["Row 3: ..."] }`.

## How a break is chosen

- Weekends (Saturday, Sunday) and fixed holidays are free. An optional holiday on a working day costs one optional
  pick. Any other working day costs a leave.
- Each month is planned on its own, with the full `use` allowance: the result is the best single break per month,
  not a plan for spending the balance across the year.
- A break is listed under the month it starts in. The winner is the longest; ties go to the one that spends the
  fewest leaves and picks, then the earliest.
- `alternatives` holds every other break in the month that is as long and costs the same, in the same shape as
  `best`. In a month with no holiday that is every weekend, with the leave before it or after it.
- `withoutLeave` is the longest break in the month that costs nothing; it has its own `alternatives`.
- The calendar reaches 14 days into the neighbouring years, so a break that runs past mid-January of the next
  year is cut off there.
