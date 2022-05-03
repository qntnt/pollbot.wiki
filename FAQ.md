
### How can I change when a poll closes?

Use the `/poll update` command. `/poll update poll_id:<id> closes_at:<ISO-format date time>` is what you're looking for.

> ISO-format is just a standard format for dates. it's more catered to programs and programmers, but it's a standard way to handle timezones and other stuff. You can use a tool like [this](https://www.silisoftware.com/tools/date.php?inputdate=12%3A30+PM+May+29%2C+2022+PST&inputformat=text) to help find an ISO-format date string to use.
> If you want to put in a simple date, without a timezone. The time will default to midnight of the previous day. For example, `2022-05-20` would close on May 19th at midnight UTC.
> **ISO formatted dates are generally in UTC timezone, so be sure to adjust the time for your timezone.**

### How can I reopen a poll that has already closed?

Use the `/poll update` command. Just [change the time that the poll closes](#how-can-i-change-when-a-poll-closes) to a new time in the future.
