# DroidHub Cloud uptime: <!--live status--> **🟩 All systems operational**

[Status page](https://droidhub-oss.github.io/uptime/) ·
[Outages](../../issues?q=label%3Astatus)

[Upptime](https://upptime.js.org) checks
[platform.droidhub.cloud/api/health](https://platform.droidhub.cloud/api/health):
the console and the media server. When it fails three times in a row, Upptime opens
an issue; the next check that gets an answer closes it.

<!--start: status pages-->
<!--end: status pages-->

## How often it really runs

The workflow asks for a run every 5 minutes. GitHub decides when it runs, and that
is far less often: another Upptime repository on the same schedule got one about
every 5 hours between October and December 2026. An outage can go unseen for hours,
and a short one can be missed.

- [Every scheduled check so far](../../actions/workflows/uptime.yml?query=event%3Aschedule)
- Check now: Actions → Uptime CI → Run workflow

Changing the `cron` line seems to send the workflow to the back of GitHub's queue, so
leave it alone unless it has to change.

The health check never touches the database, so checking it often costs nothing.

## Changing it

- What is checked, and the status page: [.upptimerc.yml](.upptimerc.yml)
- The page's colours and icon: [assets](assets)
- Upptime's version: the commit in both files under [.github/workflows](.github/workflows)

`history/`, `api/` and `graphs/` are written by Upptime.
