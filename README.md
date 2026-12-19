# Tunes · Spotify sign-in callback

The page Spotify returns to after "Sign in with Spotify" in Tunes, a G2 glasses app.

It holds no secret and sends nothing anywhere. It hands the sign-in code back to the Tunes page that started the sign-in, or shows the code to copy into Tunes. The code is useless without the PKCE verifier, which never leaves the phone.

Source: [apps/tunes/callback.html](https://github.com/JoshUnity/g2-hud/blob/main/apps/tunes/callback.html) in g2-hud.
