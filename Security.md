LizardKing can read every file your account can, so it is careful about who
can talk to it.

## Only this computer

It listens on **127.0.0.1** only: nothing on your network can reach it. There
is no setting to change that, on purpose.

## No login

LizardKing is a stand-alone app for you: it asks for no password and no key.
Because it only listens on 127.0.0.1, another account on the same computer
could reach it, so run it on a computer that is yours.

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
