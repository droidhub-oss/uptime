# DroidHub Cloud uptime

Every 5 minutes, a GitHub Action checks
[platform.droidhub.cloud/api/health](https://platform.droidhub.cloud/api/health):
the console and the media server. When it fails three times in a row, it opens an
[issue labelled `down`](../../issues?q=label%3Adown); when it answers again, the
issue gets a comment and closes. Closed issues are the outage history.

The health check never touches the database, so checking it this often costs
nothing.
