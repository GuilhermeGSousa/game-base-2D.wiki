## Setting up environment variables and secrets
In order for this workflow to be able to automatically publish your builds, you'll first need to setup some environment variables on your Github Settings (`Settings->Secrets and variables`)

### Variables
![image](https://github.com/user-attachments/assets/4371abfc-8155-42b8-ba36-59b5d7f1a21a)
You'll need the following two variables:
- `ITCH_USERNAME`: On your profile page, this will be what precedes `.itch.io`
- `ITCH_GAME_ID`: On your game page, this will be what comes after the URL to your profile page.
The URL to your game should therefore look something like:
`ITCH_USERNAME.itch.io/ITCH_GAME_ID`.

### Butler API Key
![image](https://github.com/user-attachments/assets/e346dd60-eff0-4a19-aeb7-8726a32d60cf)
You'll need to use butler to authenticate to itch.io and generate an API key. [This page explains how you can do that].

With these setup, you should be able to publish a *web build* of your game by going to `Actions->CI->Run Workflow`. By default, this won't run on every commit you do, but you can change [publish.yml](https://github.com/GuilhermeGSousa/game-base-2D/blob/master/.github/workflows/publish.yml) to have it do what you want!

## Making changes to the workflow
TODO