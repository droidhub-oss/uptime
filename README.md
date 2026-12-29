# DroidHub Cloud uptime

A GitHub Action checks
[platform.droidhub.cloud/api/health](https://platform.droidhub.cloud/api/health):
the console and the media server. When it fails three times in a row, it opens an
[issue labelled `down`](../../issues?q=label%3Adown); the next check that gets an
answer comments and closes it. Closed issues are the outages a check saw.

## How often it really runs

The workflow asks for a run every 5 minutes. GitHub decides when it runs, and
that is far less often. On 29 December 2026 it had not started one scheduled run
in the first 3 hours 40 minutes. Most new public repositories we compared had
waited 7 to 9 hours for their first, then got one about every 6 hours.

So an outage can go unseen for hours, and a short one can be missed. Don't rely
on this as the only alarm.

- [Every scheduled run so far](../../actions/workflows/check.yml?query=event%3Aschedule)
- Check now: Actions → Check → Run workflow

Changing the `cron` line seems to send the workflow to the back of GitHub's
queue, so leave it alone unless it has to change.

The health check never touches the database, so checking it often costs nothing.
