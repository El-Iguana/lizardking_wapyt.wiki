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

Nothing goes to the internet: LizardKing makes no requests of its own there. A
network stream you open is fetched from where you point it.

On your **local network**, it only talks to media servers when you open
**Network (DLNA)**: it sends a standard SSDP search, which stays on your
network, and browses and plays from the servers that answer. It will only play
addresses on a server it found that way.

The servers it finds are remembered (name, identifier and address, in
`state.json` with your other settings) so they open without a new search. A
remembered server is asked who it is before it is used, and only counts if it
is the same server; nothing on the network is contacted until you open the
media servers or play something from one.
