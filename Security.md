LizardKing can read every file your account can, so it is careful about who
can talk to it.

## Only this computer

It listens on **127.0.0.1** only: nothing on your network can reach it. There
is no setting to change that, on purpose.

## Only you on this computer

Every account on a computer can reach 127.0.0.1, so LizardKing also asks for an
**access key**, as Jupyter does:

- The link it prints ends in `?key=…`. Opening it gives your browser a cookie,
  and from then on the plain address works.
- Without the key or the cookie, every page, call and media address answers
  *LizardKing is locked*.
- The key is in `~/.local/share/lizardking/access.key`, readable only by you,
  and stays the same between runs, so bookmarks keep working.
- Delete that file to make a new key; old cookies stop working.

On a computer only you use, `LIZARDKING_NO_KEY=1` turns the key off.

## No other web page can reach your files

- Media addresses never contain a path: each file you open gets a random
  token, and only the page itself can create one.
- pyTincture only accepts the page's calls from LizardKing's own address, so
  another site open in your browser can't call them.
- The page's Content-Security-Policy is pyTincture's, plus permission to play
  media and fetch network streams.

## What leaves your computer

Nothing. LizardKing makes no requests of its own to the internet. A network
stream you open is fetched by your browser from where you point it.
