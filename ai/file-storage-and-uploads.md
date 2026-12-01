# File Storage and Uploads

> Where user files live, how `mwmod_mw_helper_fileman` validates an upload, what is
> blocked regardless of config, and how public files should be exposed. Verified
> against `helper/fileman.php`, `ap/apabs.php` and `public_html/.htaccess` files.

## Two storage areas

| Area | Path | Served by web? | Use for |
|---|---|---|---|
| private | `src/appdata` (`userfiles`) | no | attachments, generated documents, imports |
| public | `src/public_html/data` (`userfilespublic`) | yes, under `/data/` | images referenced by URL |
| ad-hoc public | `src/public_html/uploads/<app>/` | yes, under `/uploads/...` | project-specific receipts and proofs |

Access them through the app object, never by concatenation:

```php
$dir = $ap->get_sub_path("adjuntos/2026", "userfiles");       // creates nothing
$url = $ap->get_public_userfiles_url_path();                  // "/data"
$pm  = $ap->get_sub_path_man("contratos", "userfiles");       // path helper object
```

`get_sub_path()` normalises slashes and rejects null bytes, control characters,
backslashes and `..` segments (`ap/apabs.php` around lines 772-855). A path built
outside it is an injection bug waiting for a filename.

## The upload helper

`$ap->getFileManager()` returns `mwmod_mw_helper_fileman` (submanager `fileman`).

Typical flow:

```php
$fm = $ap->getFileManager();
$dir = $ap->get_sub_path("adjuntos", "userfiles");
$name = $fm->upload_file(
    "comprobante",   // $_FILES input name
    $dir,
    false,           // file to delete first, if any
    false,           // isimg: restrict to jpg/gif/png
    false,           // new filename (false = derive from the original)
    true,            // replace if exists
    true,            // URL-safe filename
    false            // extra allowed extensions
);
if (!$name) {
    // rejected or failed; details in the last-upload info
}
```

Supporting methods:

- `check_uploaded_file($input, ...)` — validates without moving; returns info with
  `_allowed_`.
- `get_uploaded_file_info($input, ...)` — normalised metadata (name, extension,
  tmp name, size).
- `check_uploaded_file_multiple()` / `upload_file` with `is_multiple()` — handles
  `name="file[]"`.
- `process_upload_input($input, $path, ...)` — the pair "upload or delete" used by
  forms: if `$input["delete"]` is set, removes the file instead.
- `check_and_create_path($path)`, `create_sub_dir()`, `get_sub_dirs()`,
  `delete_path()`, `delete_empty_dirs()`.
- `get_max_upload_size_bytes()` — `min(upload_max_filesize, post_max_size)`; it
  reports the PHP limit, it does not enforce it.
- `get_url_secure_filename()` — slugifies a filename for URLs.

## What is always blocked

`get_init_notallowed_exts()` (`helper/fileman.php:26`) is a hard blacklist:

```
htaccess, php, php5, php3, php4, phtml, pl, py, jsp, asp, shtml, sh, cgi
```

`check_ext()` consults the blacklist before the whitelist, so adding `php` to
`upload_allowed_extensions` does **not** enable PHP uploads. Images are limited to
`jpg, gif, png` by `get_init_allowed_img_exts()`.

The default whitelist comes from `cfg.ini:upload_allowed_extensions`
(`helper/fileman.php:19`), falling back to a built-in list of office, image, audio
and archive formats.

## Public folders must not execute code

`public_html/uploads/palpung/.htaccess` is the pattern to copy for any public
upload folder:

```apache
<FilesMatch "\.(php|phtml|phar|cgi|pl)$">
    Require all denied
</FilesMatch>
Options -Indexes
```

Nginx equivalent: a `location` for the folder with
`location ~* \.(php|phtml|phar|cgi|pl)$ { deny all; }` and no PHP handler. See
`ngix/nginx-meralda-includes.conf`.

Storing user files inside `public_html` also means they are outside the private
`appdata` tree: do not put anything confidential there.

## Images and thumbnails

`mainap->get_submanager("imgman")` (`helper/img/imgman.php`) wraps image
handling; the form layer uses `mwmod_mw_html_img` and the cropper assets under
`/res/cropper/`. For a simple resize, prefer the helper over raw GD calls so
orientation and format handling stay consistent.

## DevExtreme file manager

If a UI needs a file browser, use the DevExtreme FileManager provider
(`devextreme/filemanager/provider.php`) rather than exposing `appdata`. It is
documented together with the editor in `ai/html-editor-file-manager.md`,
including the permission checks and the server-side security rules it enforces.

## Rules for agents

1. Resolve every path through `get_sub_path()` / `get_sub_path_man()`; never build
   paths from request data.
2. Private data goes to `appdata`; if it must be downloadable, stream it through a
   controller that checks permissions, do not copy it into `public_html`.
3. Use `upload_file()` (or `process_upload_input()`) so the blacklist, URL-safe
   names and replace/delete semantics apply.
4. Add the no-execute `.htaccess` and the Nginx equivalent whenever you create a
   public upload folder.
5. Treat `get_max_upload_size_bytes()` as information for the UI; enforce limits in
   PHP ini and mention them in deployment docs.
