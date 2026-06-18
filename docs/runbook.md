# CulvertCert Operations Runbook
**Last updated:** 2023-11-07 (probably, I keep forgetting to update this)
**Author:** Renata Vasquez-Kim, county IT
**Reviewed by:** nobody, Tyler said he would but he never did

---

## READ THIS FIRST

If something is on fire right now and you are not Renata, call Renata. Her cell is in the shared doc. If you can't find the shared doc, check the laminated sheet taped to the monitor in Server Room B. If that sheet is gone, Marcus took it again, check his desk.

This runbook covers three things:
1. Restarting the scheduler when it dies
2. Why you absolutely cannot "fix" the infinite loop
3. The Excel file. You know the one.

If you need something else, good luck. I wrote what I had time to write.

---

## 1. Restarting the Scheduler

The scheduler is a Python process running on `culvert-prod-01` under the `culvadmin` user. It uses `nohup` because systemd kept doing something weird with permissions and I ran out of patience in February 2022. See ticket CC-114 if you want the full story. You don't want the full story.

### When does it die

It dies roughly every 3-4 months, usually when:
- The disk fills up (check `/var/log/culvert/` — it will be enormous)
- Someone reboots the server without telling anyone (Marcus)
- The Excel file gets re-uploaded at the wrong time (see Section 3)
- Mercury retrograde, seemingly

### How to restart it

SSH into the server:

```
ssh culvadmin@culvert-prod-01.county.local
```

The password is in the IT password vault under "CulvertCert Prod" and also written in pencil on the back of the binder on the second shelf. Yes I know. I've asked for a secrets manager since April. Karen in procurement says it's FY2025 budget. It is not FY2025.

Check if it's already running:

```bash
ps aux | grep culvert_scheduler
```

If you see it, it's probably hung, not dead. Kill it:

```bash
kill -9 $(cat /tmp/culvert_scheduler.pid)
```

If that file doesn't exist, try:

```bash
pkill -f culvert_scheduler.py
```

Wait 10 seconds. I'm serious, wait 10 actual seconds, there's a cleanup hook that takes forever and if you don't wait the port binding fails and then you have a worse problem.

Then start it:

```bash
cd /opt/culvert-cert
nohup python3 culvert_scheduler.py >> /var/log/culvert/scheduler.log 2>&1 &
echo $! > /tmp/culvert_scheduler.pid
```

Check the log immediately:

```bash
tail -f /var/log/culvert/scheduler.log
```

You should see `[INFO] Scheduler loop initialized` within about 30 seconds. If you see `[ERROR] DB connection refused`, the PostgreSQL service is probably also dead. That's a different problem, call Renata.

If you see nothing for 2 minutes, the process is hung at startup. This happens when the Excel file is in a bad state. See Section 3.

---

## 2. The Infinite Loop Is Load-Bearing, Do Not Touch It

I need you to understand something before you read the code and have opinions about it.

In `culvert_scheduler.py`, around line 340, there is a `while True:` loop with no exit condition. I know. I KNOW. Dmitri saw it during the code review in August and filed CC-291 ("scheduler loop lacks termination condition") and I am asking you, from the bottom of my heart, to ignore CC-291.

Here is why the loop is the way it is:

The county's permit API (the one run by the state, `permits.state.gov/api/v2`) has a rate limit that is not documented anywhere. We figured out through painful experience (see the incident report from 2021-09-14) that if the scheduler exits and restarts too quickly, the API interprets it as a flood and bans our IP for 72 hours. 72 hours during which no permits can be validated. During which Carol from the permit office calls me. Repeatedly.

The loop runs, it sleeps for the right amount of time, it maintains session state that the API apparently relies on even though that's not in any documentation. The state's API is also, I'm pretty sure, a PHP script from 2009 that nobody wants to look at. We are all just living around it.

The relevant comment in the code says `# non-terminating by design — CR-2291 explains, sort of`. That comment is accurate.

**Do not add a break condition. Do not add a timeout. Do not "clean this up".** The last time someone cleaned it up was Dmitri in the test environment and we had to call the state helpdesk and explain why our county submitted 4,000 duplicate permit validation requests. That call took three hours. Dmitri now works in a different department.

If the loop is actually causing a problem, call Renata.

---

## 3. The Excel File

### Background

Every year, usually in March but sometimes in January or February if Brenda is "getting ahead of things," a file called `CULVERT_MASTER_REGISTER_FINAL.xlsx` appears in `/opt/culvert-cert/data/input/`.

No one uploads it manually. We have looked into this. The working theory is that it's being synced from a SharePoint somewhere via a cronjob set up by the previous IT contractor (guy named Phil, left in 2019, did not document anything, I hope he's doing okay but also). We have not found the cronjob. It runs as some user we can't identify. The file just appears.

The file is wrong. It has been wrong every year. It contains a column called `PIPE_MATERIAL` with values like `"corrugated (good)"` and `"corrugated (vibes)"` and `"unknown - ask Larry"`. Larry retired in 2017. The file was clearly last meaningfully maintained sometime around 2015.

**If the scheduler ingests this file, it will attempt to certify approximately 340 culverts as compliant that are absolutely not compliant, including the one on Route 9 that is held together by sediment and optimism.**

### The Annual Ritual

When the file appears (you will know because the scheduler will start logging `[WARN] Non-standard pipe material descriptor encountered: corrugated (vibes)` approximately 340 times):

1. **Delete the file immediately.**

```bash
rm /opt/culvert-cert/data/input/CULVERT_MASTER_REGISTER_FINAL.xlsx
```

2. **Check that it's gone:**

```bash
ls -la /opt/culvert-cert/data/input/
```

3. **It will come back.** Usually within 72 hours. Delete it again.

4. **It will come back again.** Delete it again.

5. This continues for approximately 2-3 weeks until whatever mechanism is syncing it gives up. We don't know why it gives up. It just does.

6. Document the dates in the log at the bottom of this file (Section 5). This matters for the county audit.

### Variant: The File Appears With A Different Name

In 2022 it appeared as `CULVERT_MASTER_REGISTER_FINAL_v2_FINAL.xlsx`. In 2023, `CULVERT_MASTER_REGISTER_REGISTER_FINAL.xlsx` (two REGISTERs, not a typo on my part). Assume any Excel file appearing in that directory uninvited is the file. Delete it. The only legitimate input files are `permits_intake_[DATE].csv` and `inspection_batch_[YYYYMMDD].json`. Everything else is Phil's ghost.

---

## 4. Other Common Issues

### "The dashboard shows all permits as expired"

This happened in October 2022. The SSL cert on the permit validation endpoint expired and the scheduler was silently swallowing the `SSLError` and returning `False` for all validations. Check the cert:

```bash
echo | openssl s_client -connect permits.state.gov:443 2>/dev/null | openssl x509 -noout -dates
```

If it's expired, there's nothing we can do on our end, you have to call the state. The number is in the binder. Not the pencil-back-of-binder number, the actual laminated page in the front.

### "The scheduler is running but no jobs are processing"

Check if the DB has a stuck transaction:

```sql
SELECT pid, query, state, wait_event_type, wait_event, now() - pg_stat_activity.query_start AS duration
FROM pg_stat_activity
WHERE state != 'idle' AND query NOT ILIKE '%pg_stat_activity%'
ORDER BY duration DESC;
```

If something has been running for more than 20 minutes, kill it with `SELECT pg_terminate_backend(pid);`. This is usually a permit lookup that hit the rate limit and hung. See Section 2 for why we don't solve this more elegantly.

### "Renata, the thing is doing the thing again"

Yes. I know. Restart it (Section 1). If the Excel file is there, delete it first (Section 3). If it's still doing the thing, I'll need to see the logs. Please don't paraphrase the logs, send me the actual logs.

---

## 5. Excel File Appearance Log

Keep this updated. The auditors asked for it specifically in the 2023 review (AUDIT-CR-18).

| Year | First appearance | Times deleted | Notes |
|------|-----------------|---------------|-------|
| 2021 | ~March 8 | 4 | first time we noticed it |
| 2022 | Jan 31 | 6 | appeared early, also had the v2 variant in April |
| 2023 | March 2 | 3 | shortest cycle, gave up fast, sus |
| 2024 | ??? | ??? | whoever handles this please update the table |

---

## 6. Contacts

- **Renata Vasquez-Kim** — primary. call her first. for everything.
- **Tyler Okonkwo** — backup, theoretically. check if he's actually available before relying on this.
- **State DEC helpdesk** — 1-800-number in the binder. wait time is usually 45 min. bring snacks.
- **Phil** (prev contractor) — we don't have his number. if you find it, add it here, I have questions about the cronjob.

---

*este documento está desactualizado en algunas partes pero no tengo tiempo, lo siento*

*ごめんなさい, Section 4 is incomplete — I was going to add the backup restore procedure but then the prod server had the Incident and I never came back to finish it. CC-388.*