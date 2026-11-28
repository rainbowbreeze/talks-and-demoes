# OpenClaw talk

## What is OpenClaw
https://docs.openclaw.ai
Stars
- Show the diagram on the page
- Star page: https://www.star-history.com/?repos=openclaw%2Fopenclaw&type=date&legend=top-left
- https://www.star-history.com/?repos=vercel%2Fnext.js&type=date&legend=top-left

It's an AI Agent
Pros
- Automata tasks
- Integrate with Telegram, Whatsapp, Discord, etc, and not a dedicated standalone app
- Most successful project on GitHub ever
- Proactive, always on
- Multimodello (ottimo per la tokenomics)
Cons
- Security (modify the system, prompt injection)




## Install on VPS
https://docs.openclaw.ai/install/gcp

### Create the VM
Demo of CE creation in GCP

gcloud config set project openwebui-475012
gcloud compute ssh openclaw-test1 --zone=europe-west8-c

### General packages
sudo apt install git vim lsof


### Docker
https://docs.docker.com/engine/install/debian/

```
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```
# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```
sudo usermod -aG docker $USER
```


```
sudo docker run hello-world
```


### Install Openclaw

#### As a node package
Prereqs
Node 22 or newer
Check your Node version with node --version if you are unsure.

Quick install, using a npm package: https://docs.openclaw.ai/#quick-start



#### Docker, locally
```
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

Now, follow docker specific instructions at https://docs.openclaw.ai/install/docker
```
./docker-setup.sh
```

With an image
```
OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:main-slim" OPENCLAW_HOME_VOLUME="/home/rainbowbreeze/openclaw-data" ./docker-setup.sh
```

And if the setup break, restart with
docker compose run --rm openclaw-cli onboard
(openclaw configur later on)

To get the token
docker compose run --rm openclaw-cli dashboard --no-open



#### Full dev install
Full dev install: https://docs.openclaw.ai/start/getting-started

```
Fastest chat: open the Control UI (no channel setup needed). Run openclaw dashboard and chat in the browser, or open http://127.0.0.1:18789/ on the gateway host. Docs: Dashboard and Control UI.
```

Launch the script
```
curl -fsSL https://openclaw.ai/install.sh | bash
```


API KEY: AIzaSyCIHnmAs28gUc0QzZGnWsVuw8L0mVlT9tQ
Telegram key: 8610648831:AAGDy3t1g1_2nCWWNvj1L4bv7W6Kigasdtc
Nano banana

/bin/bash -c "$(curl -fsSL                                            │
│  https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

## Onboard

https://docs.openclaw.ai/start/getting-started
https://docs.openclaw.ai/start/wizard

Run the wizard and start configuring the core elements
openclaw onboard --install-daemon

Checks
openclaw gateway status

To check logs
openclaw gateway --port 18789 --verbose

Gateway in foreground:
openclaw dashboard

To relaunch config of specific elements
openclaw configure

To get dashboard token
openclaw dashboard --no-open

Send a message
openclaw message send --to +1234567890 --message "Hello from OpenClaw"

Talk to the assistant (optionally deliver back to any connected channel: WhatsApp/Telegram/Slack/Discord/Google Chat/Signal/iMessage/BlueBubbles/IRC/Microsoft Teams/Matrix/Feishu/LINE/Mattermost/Nextcloud Talk/Nostr/Synology Chat/Tlon/Twitch/Zalo/Zalo Personal/WebChat)
openclaw agent --message "Ship checklist" --thinking high


The onboard will share how to install brew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
(or you can ask the agent to install brew for you)




## Configure first agent

gcloud compute ssh openclaw-test1 --zone=europe-west8-c -- -L 18790:127.0.0.1:18789

Fetch a fresh tokenized dashboard link:
docker compose run --rm openclaw-cli dashboard --no-open

If Control UI shows unauthorized or disconnected (1008): pairing required, approve the browser device:
docker compose run --rm openclaw-cli devices list
docker compose run --rm openclaw-cli devices approve <requestId>



## Quality of life impovements

Connect SSH on Visual Studio
https://docs.cloud.google.com/sdk/gcloud/reference/compute/config-ssh
- gcloud compute config-ssh makes SSHing to virtual machine instances easier by adding an alias for each instance to the user SSH configuration (~/.ssh/config) file.

gcloud compute config-ssh

Configure VS to access the VM filesystem.




## Look at the files in the filesystem
https://docs.openclaw.ai/pi

Context and workspace files
https://docs.openclaw.ai/concepts/context to show the main files
https://docs.openclaw.ai/concepts/agent-workspace to show the meaning of each file

Git backup of the agent workspace




## Interact with the TUI / W

openclaw tui
gcloud compute ssh openclaw-test1 --zone=europe-west8-c -- -L 18790:127.0.0.1:18789




## Telegram Setup simple

https://docs.openclaw.ai/channels/telegram

Configure with
openclaw configure to add telegram token

Talk about pairing in DM (the easiest way)



## Some tests and main session




Talk about group (the best way to have separate context)
If the bot must see all group messages, either:
disable privacy mode via /setprivacy, or
make the bot a group admin.


## Skills and tools


Circular Image at https://yu-wenhao.com/en/blog/openclaw-tools-skills-tutorial/

Tools are organs — they determine whether OpenClaw can do something. read and write let it access files, exec lets it run system commands, web_search lets it search like Google, web_fetch lets it read web pages, browser lets it interact with pages (click buttons, fill forms, take screenshots). Without a Tool enabled, it’s like having no hands — nothing gets done.

Skills are textbooks — they teach OpenClaw how to combine Tools to accomplish tasks. gog teaches it how to use Google Workspace for email and calendar, obsidian teaches it how to organize notes, github teaches it how to work with repos, slack teaches it how to send messages to channels. The 53 official Skills cover notes, email, social media, development, smart home, and more.

Example: You install the obsidian Skill. OpenClaw now knows how to organize notes — but without the write Tool enabled, it can’t write files at all. Skills are manuals. The real switches are in Tools.


## Prompt
Set the objective
Cosa puoi fare per me? Di quali strumenti hai bisogno per arrivare all'obiettivo?


## Security
Lethal Trifecta


https://lumadock.com/tutorials/openclaw-secrets-management
.env files in `~/.openclaw/.env`


## Links

Agents
- https://github.com/msitarzewski/agency-agents

Installation
- ClawdBot Full Tutorial for Beginners: SECURE Setup Guide - https://www.youtube.com/watch?v=tnsrnsy_Lus

