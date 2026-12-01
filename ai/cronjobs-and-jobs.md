# Cron Jobs and the Jobs Framework

> How a PHP file under `public_html/cronjobs/` becomes a scheduled job, how the
> manager finds it, what it stores, and where the log goes. Verified against
> `src/mwap/modules/mw/jobs` and `src/public_html/cronjobs`.

## Execution path

```
crontab
  → php public_html/cronjobs/<submanager>/<job>.php
      → include ../cronjobinit.php      (boots the app, defines the helper)
      → mw_exec_cron_job_on_file(__FILE__)
          → jobs main manager
              → ap->get_submanager("<submanager>")
              → $submanager->jobs_man->exec_job_as_cron("<job>")
```

`cronjobinit.php` derives both identifiers from the file path:

```php
$mancod = basename(dirname($file));                                  // submanager code
$jobcod = substr(basename($file), 0, strripos(basename($file), ".")); // job code
```

So `/cronjobs/billing/closeperiod.php` runs the job `closeperiod` of the app
submanager `billing`. Renaming the file renames the job: the path is the identity.

## Turning a submanager into a job provider

The submanager must implement `mwmod_mw_jobs_apsubmaninterface`
(`jobs/apsubmaninterface.php`): `__get_ap_submanager_cod()`,
`create_jobs_man()`, `__get_priv_jobs_man()`. The framework loads it by code
(`jobsmainman.php::load_manager()`), checks the interface with
`class_implements()`, and uses `$submanager->jobs_man`.

Canonical example: `jobs/debug/apsubman.php`.

```php
class mwap_billing_ap extends mwmod_mw_ap_def2 {
    function create_submanager_billing() {
        return new mwap_billing_man($this);
    }
}
```

```php
class mwap_billing_man extends mw_apsubbaseobj implements mwmod_mw_jobs_apsubmaninterface {
    private $jobs_man;

    final function __get_priv_jobs_man() {
        if (!isset($this->jobs_man)) {
            $this->jobs_man = $this->create_jobs_man();
        }
        return $this->jobs_man;
    }

    function create_jobs_man() {
        $man = new mwmod_mw_jobs_jobsman($this);
        $man->add_item(new mwap_billing_closeperiod_job($man));
        return $man;
    }
}
```

## Writing a job

```php
class mwap_billing_closeperiod_job extends mwmod_mw_jobs_job {
    function __construct($jobs_man) {
        $this->init("closeperiod", $jobs_man);
        $this->log_on_exec_enabled = true;
        $this->timeout = 120;      // seconds, declared by the base class
        $this->stats_enabled = true;
    }

    function exec_job() {
        // do the work; return a truthy result on success
        return 1;
    }
}
```

Contract from `jobs/job.php`:

- must call `init($cod, $jobs_man)` in the **constructor**;
- `exec_job()` does the work and returns the result;
- `allow_exec` / `allow_exec_as_cron()` can veto execution;
- `log_on_exec_enabled` writes a row to `mwaplogs/cronjobs.csv`;
- `stats_enabled` records execution counters;
- `timeout` and `dnstimeout` are declared defaults (30 / 15 s), not enforced by
  the runner itself.

Do not use PHP 4 style constructors (`function ClassName(...)`). They are not
constructors in PHP 8, so `init()` never runs and the job silently disappears from
its manager. `jobs/debug/job1.php` still has that shape: treat it as dead code, not
as an example to copy.

## Statistics and logs

- Per job, `register_exec_stats()` writes `execs_num`, `first_exec`, `last_exec`
  and a short ring of recent results into tree data managed by the jobs manager
  (files under `src/appdata`).
- The CSV log lives at `src/mwaplogs/cronjobs.csv`; columns:
  `manager; job; date; result; time(secs)`. `never_log = true` on the main
  manager disables it, and `clear_log()` deletes the file.
- The admin UI exposes it under Configuration → System → Cronjobs
  (`ui/system/cronjobs.php`, children `log` and `info`). This is read-only
  observability; jobs are not triggered from the UI.

## HTTP access to cron files

`public_html/cronjobs/.htaccess` contains:

```apache
Order deny,allow
deny from all
allow from ::1
```

Only IPv6 localhost can call it over HTTP. A crontab entry that runs
`php /path/cronjobs/...` is unaffected and is the recommended way. If a host has no
cron and must use an HTTP scheduler, change the allow list deliberately and keep the
file unguessable — but understand that the file executes jobs with full app
privileges.

## Testing a job by hand

```bash
php src/public_html/cronjobs/jobsdebug/job.php
```

`jobsdebug` is the core demo provider (`jobs/debug/apsubman.php`). If it prints
nothing, check that the submanager is registered in the app and that the job's
constructor actually ran.

## Rules for agents

1. One file per job, path `cronjobs/<submanager>/<job>.php`; never add logic to the
   file beyond the two standard lines.
2. Always use `__construct()` and call `init()` first.
3. Jobs must be idempotent and safe to re-run: cron may overlap or repeat after a
   crash. Guard with a lock row or a status column.
4. Send mail through the mail queue, not directly from a job, when volume matters.
5. Log through `log_on_exec_enabled` instead of inventing another file; the CSV is
   what support reads.
