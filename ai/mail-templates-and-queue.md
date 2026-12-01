# Mail: Templates, Mailer and the Queue

> How Meralda composes and sends mail, what the templates look like, and how the
> database-backed queue with its cron job fits together. Verified against
> `src/mwap/modules/mw/mail`, `lng/mailmsg` and `src/app/mailmsgs`.

## Pieces

| Class / folder | Role |
|---|---|
| `mwmod_mw_mail_mailer_man_system` | reads `app/cfg/sysmail.php`, configures PHPMailer, sends immediately |
| `mwmod_mw_mail_mailer_man_systemwithqueue` | same, plus a queue manager |
| `mwmod_mw_mail_queue_systemman` | table `mail_queue`, queue CRUD, registers the `sendnext` job |
| `mwmod_mw_lng_mailmsg_man` / `item` | loads `subject.txt`, `plain.txt`, `html.html` per language |
| `app/mailmsgs/<code>/` | project templates |
| `mwmod_mw_mail_queue_tempmsg` | in-memory message used both to queue and to send |

The default app manager `mwmod_mw_ap_def` wires `sysmail` to
`systemwithqueue` and `mailqueue` to `mwmod_mw_mail_queue_systemman`
(`ap/def.php`).

## SMTP configuration

`app/cfg/sysmail.php` must return `$data`:

```php
<?php
$data = array(
    "auth" => array(
        "Host" => "smtp.example.com",
        "SMTPAuth" => true,
        "Username" => "noreply@example.com",
        "From" => "noreply@example.com",
        "Sender" => "noreply@example.com",
        "Password" => "...",
        "Port" => "587",
        "useSMTPssl" => false,
        "SMTPSecure" => "tls",
        "Helo" => "",
        "FromName" => "My App",
    ),
    "header" => array("Organization" => "My App"),
    "replyto" => array("address" => "reply@example.com", "name" => "Support"),
);
```

`cfg_phpmailer()` (`mail/mailer/man/abs.php`) maps those keys to PHPMailer and
always calls `IsSMTP()`. `cfg/sysmail/setupphpmailer.php`, if present, is included
with `$phpmailer` in scope for anything the array cannot express.

Note: `auth.Username` also sets `From` and `Sender` when `From` is absent. If the
SMTP account cannot send as the From address, set `auth.From` explicitly.

## Message templates

A message code, for example `user_reset_pass_request`, is a folder:

```
src/app/mailmsgs/user_reset_pass_request/
    subject.txt
    plain.txt
    html.html
    img/            (optional inline images)
```

Lookup order (`lng/mailmsg/item.php::get_file_posible_locations()`):

1. `instance/mailmsgs/<code>/<lng>/`
2. `instance/mailmsgs/<code>/`
3. `system/mailmsgs/<code>/<lng>/`
4. `system/mailmsgs/<code>/`

First existing file wins. That gives a project four ways to override a core
template without editing the submodule.

Templates go through the placeholder matrix, so `%name%` style tokens are replaced
by the caller. `get_debug_data()` on the item reports which file was used.

## Sending directly

```php
$mailer = $ap->get_submanager("sysmail");
$msg = $mailer->new_temp_msg();
$msg->setFrom("noreply@example.com", "My App");
$msg->Subject = "Hello";
$msg->HTMLBody = "<p>Hi</p>";
$msg->AltBody = "Hi";
$msg->addAddress("user@example.com", "User");
$mailer->send_temp_msg($msg);
```

## Queuing

`queue_msg($temp_msg)` inserts a row in `mail_queue` and copies the message body
and addresses into the item's tree/string data (files under `appdata`). The table
stores only the envelope and status; the content lives outside the row.

Status values (`mail/queue/itemabs.php`):

| Value | Meaning | Set by |
|---|---|---|
| 1 | created | `queue_msg()` (transient: replaced immediately) |
| 2 | ready to send | `set_ready_to_send()`, also after a retryable failure |
| 3 | sending | just before `$phpmailer->send()` |
| 4 | failed permanently | `on_send_fail()` when `fail_num >= maxFails` (default 3) |
| 5 | sent | on success; the row is then deleted unless `dontMarkMsgAsSent` is true |

`send_msg()` deletes the row after a successful send unless
`dontMarkMsgAsSent` is set. Do not build reports that expect status 5 to exist.

The queue picks the next message with `status = 2`, ordered by `priority DESC,
fail_num ASC, id ASC`, one at a time (`get_next_msg_to_send()`).

### Required table

The core migrations (`modules/mw/dbcore/m00000*.php`) do **not** create
`mail_queue`. Columns used by the code: `id`, `date`, `status`, `priority`,
`fail_num`, `date_sent`. A project that enables the queue must create that table
in its own migrations.

## The queue cron job

`mwmod_mw_mail_queue_systemman::add_cron_jobs()` registers
`mwmod_mw_mail_queue_cronjobs_sendnext`, which calls
`send_queue_as_cronjob()` and prints `Messages sent: N`.

The jobs manager resolves a job by the **file path** under
`public_html/cronjobs/<submanager-code>/<job>.php`. For the queue that means:

```php
<?php // public_html/cronjobs/mailqueue/sendnext.php
include "./../cronjobinit.php";
mw_exec_cron_job_on_file(__FILE__);
```

Run it from the system crontab with the PHP CLI:

```cron
*/5 * * * * /usr/bin/php /var/www/site/src/public_html/cronjobs/mailqueue/sendnext.php
```

`cronjobs/.htaccess` only allows `::1` over HTTP, so an external HTTP cron will be
rejected unless that file is adjusted. CLI cron bypasses it and is the recommended
path.

## Rules for agents

1. Never send mail inline in a request path if a queue exists; queue it and let the
   cron job deliver.
2. Template overrides go in `src/app/mailmsgs/`; do not edit `src/mwap/mailmsgs`.
3. Keep `plain.txt` and `html.html` consistent; the plain part is the fallback.
4. If you add the queue to a project, add the `mail_queue` table and the
   `cronjobs/mailqueue/sendnext.php` file in the same change.
5. Do not log message bodies or SMTP passwords; `dontMarkMsgAsSent` and
   `debug_mode` are for controlled debugging only.
