# Episode 14: Reading logs

## Script

When something goes wrong, where does your computer write down what happened? A log is your computer's diary. It records who did what, and when. On Windows, open Event Viewer, then Windows Logs, then Security. Event 4624 is a successful sign in. Event 4625 is a failed sign in. On Linux, read the authentication log. Many failed passwords from one address look like someone guessing. Three things worth checking first. Repeated failed sign ins. New accounts you did not create. And activity at odd hours. That's it for this episode. See you in the next one.

## Commands in this episode

```
sudo tail -n 3 /var/log/auth.log
Windows: Event Viewer > Windows Logs > Security (events 4624, 4625)
```

## Safety

Run scans and security tests only on your own lab machines.
