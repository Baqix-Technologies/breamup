<p align="center">
  <img src=".github/logo.png" width="96" height="96" alt="Breamup logo">
</p>

<h1 align="center">Breamup</h1>

<p align="center">
  Local web development for Windows, from one folder.<br>
  Free, portable, nothing to install.
</p>

<p align="center">
  <a href="https://github.com/Baqix-Technologies/breamup/releases/latest"><b>Download</b></a>
  &nbsp;|&nbsp;
  <a href="https://breamup.baqix.com">Website and docs</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/Baqix-Technologies/breamup/issues">Report a problem</a>
</p>

---

Breamup runs your local sites with the servers they need: nginx, Apache or Caddy, PHP in
several versions, Node.js, Python, MariaDB, MySQL, PostgreSQL, Valkey and Mailpit. Each
site gets its own address with https, its own database and its own settings. Everything
lives in the folder you put Breamup in, so you can move it to another drive or a USB
stick and delete it without leftovers.

No account, no trial, no paid tier.

## What you get

- **Sites in a minute.** Start from a preset (Laravel, WordPress, Symfony, Drupal,
  Statamic, Yii, CakePHP and more), clone from Git, or add a folder you already have.
- **Pick the stack per site.** Web server, PHP version, database and cache are chosen for
  each site, and several versions run side by side.
- **Real https addresses.** `https://myshop.test/` with a certificate from a local CA
  that only your Breamup folder holds.
- **Databases ready to use.** Adminer, phpMyAdmin and HeidiSQL, plus a terminal with the
  database client already connected.
- **Xdebug in one click** for one site, without slowing down the others.
- **Mail catcher.** Mailpit keeps every mail your sites send.
- **Share your work.** A link for devices on your network, or a public link with an access
  code and an expiry time.
- **Backups.** Scheduled or by hand, checked by a real restore, with undo.
- **Deploy to your own server** over SSH, SFTP or FTPS, with a preview, health check and
  rollback.
- **Move from Laragon or XAMPP** without touching your old folders.
- **15 languages**, light and dark theme, a tray icon and a full command line (`breamup`).

## Download and start

1. Download `Breamup-<version>-windows-x64.exe` from the
   [latest release](https://github.com/Baqix-Technologies/breamup/releases/latest).
2. Put it in an empty folder of its own and run it. The first start unpacks the app next
   to it; later starts are instant.
3. Create your first site from the Sites page.

Requirements: Windows 10 (1809 or newer) or Windows 11, 64-bit. Administrator rights are
needed only once, if you want the short `.test` addresses.

### Windows SmartScreen

The exe is not code-signed, so on the first start Windows may show "Windows protected
your PC". Choose **More info**, then **Run anyway**.

To check that your download is the real file, compare its hash with `SHA256SUMS` from the
same release:

```
certutil -hashfile Breamup-<version>-windows-x64.exe SHA256
```

## Updates

Breamup checks for a new version once a day (you can turn this off in Settings) and
updates itself with **Update and restart**. Every update is signed, and Breamup refuses a
file whose signature, size or checksum does not match. Your sites and databases are kept.

Servers and runtimes (PHP, MariaDB, nginx and the rest) are downloaded from their
official sources and checked against a signed package index.

## About this repository

This repository holds the releases only: the app, its signed update manifest and the
signed package index. Breamup is closed source.

Found a bug or have an idea? [Open an issue](https://github.com/Baqix-Technologies/breamup/issues).
Please include your Breamup version (Settings, bottom of the side bar) and what you did
before the problem.

## License

Breamup is free to use and copy for your own work. It is closed source; see
[LICENSE](LICENSE). The servers and tools it downloads keep their own licenses.

Made by [BAQIX LIMITED](https://baqix.com).
