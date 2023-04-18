# Requirements

- Python 3.10+ running on Linux
- [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate): public mirrors and/or your own deployed server
- An [upgraded Twilio account](https://support.twilio.com/hc/en-us/articles/223183208-Upgrading-to-a-paid-Twilio-Account) with a [WhatsApp Sender](https://www.twilio.com/docs/whatsapp/self-sign-up)
- Git
- [nginx](https://nginx.org/en/docs/install.html)

# Setup

Begin by cloning the repository and entering its directory:

```
git clone https://github.com/hkcountryman/capstone-bot
cd capstone-bot
```

## Dependencies

You will need to [create a virtual environment](https://docs.python.org/3/tutorial/venv.html) and install all required dependencies. Inside this repository, run

```
python3 -m venv venv
. ./venv/bin/activate
pip install -r requirements.txt
```

## LibreTranslate

If you wish to host your own LibreTranslate server, you may do so according to the instructions [here](https://github.com/LibreTranslate/LibreTranslate#install-and-run). One reason to do this would be if you need faster translations, especially if you have access to an Nvidia GPU and want to [take advantage of CUDA](https://github.com/LibreTranslate/LibreTranslate#cuda). Another reason is so that WhatsApp's end-to-end encryption is not rendered useless by sending all messages over the internet to a publically hosted server.

If you choose to run the server locally, one easy way is through Docker:

```
docker-compose up -d --build
```

Note that self-hosted Docker containers may take some time to start up. Run `docker ps` to check their status (they should be "healthy", not "starting") and do not attempt to visit http://0.0.0.0:5000/ or make requests to LibreTranslate until after the server has started, as that may cause the container to have the "unhealthy" status.

## Environment variables

The system must have the following environment variables set:

- `TWILIO_NUMBER`: the Twilio phone number for your WhatsApp Sender with no punctuation except for the "+" before the country code.
- `TWILIO_ACCOUNT_SID`: [your Twilio account SID](https://www.twilio.com/docs/whatsapp/key-concepts#twilio-account-account-sid-subaccount-sid-and-project-sid)
- `TWILIO_AUTH_TOKEN`: [your Twilio account auth token]()
- `LIBRETRANSLATE`: URL(s) for LibreTranslate API mirrors, separated by spaces if you have more than one. These can be self-hosted (see [the instructions here](https://github.com/LibreTranslate/LibreTranslate#install-and-run)) or they can be public servers (see [the list of mirrors](https://github.com/LibreTranslate/LibreTranslate#mirrors)). For development, "https://libretranslate.com/" is fine to use, but if you intend to use it in production the developers ask that you purchase an API key. The other mirrors or a self-hosted server do not require an API key.
- `TRANSLATION_TIMEOUT`: optional; the (integer) seconds for a translation request to time out. If using the public LibreTranslate mirrors, we recommend 10.

## JSON user file

The superuser must run the setup script prior to starting the server (note that it requires activation of the virtual environment to run):

```
python3 ./setup.py
```

The script generates a JSON file that includes the superuser as a user with their Whatsapp phone number (including '+' and country code), their preferred display name (no spaces allowed), and their preferred language code. The JSON file is encrypted via an [AES 128-bit cipher](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) key.

The script also generates a JSON file for messaging logging to be utilized for statistics generation. The JSON file is encrypted in the same manner with a different AES 128-bit cipher key.

# To deploy

You can deploy in any Linux environment, on either a local machine, a VPS, or an online service like Heroku or AWS. You will run the Flask app on [Gunicorn](https://gunicorn.org/), a Python WSGI HTTP server, proxied behind [nginx](https://nginx.org/), an HTTP proxy server.

## Gunicorn

It will be installed already in the virtual environment. Run as [described here](https://docs.gunicorn.org/en/latest/run.html#gunicorn). `wsgi.py` imports Flask and starts the example, so to run the server on port 8080, you could use

```
gunicorn -b 0.0.0.0:8080 'wsgi:app'
```

Be sure the environment variables are set before attempting to start Gunicorn or the server will fail to start. If all goes well, the output should look like this example:

```
[2023-04-14 12:03:37 -0700] [17775] [INFO] Starting gunicorn 20.1.0
[2023-04-14 12:03:37 -0700] [17775] [INFO] Listening at: http://0.0.0.0:8080 (17775)
[2023-04-14 12:03:37 -0700] [17775] [INFO] Using worker: sync
[2023-04-14 12:03:37 -0700] [17777] [INFO] Booting worker with pid: 17777
```

Note that the output includes the daemon's PID. [Here are the different signals you can send to the Gunicorn daemon.](https://docs.gunicorn.org/en/stable/signals.html) For example, you could gracefully shut down your server with a `SIGTERM` signal sent to the PID listed in the second line of output:

```
kill -TERM 17775
```

## Nginx

As a proxy server, nginx will receive requests from the outside world to pass to your WSGI server as well as listen for responses from the WSGI server to forward back to the outside world.

See [the Gunicorn docs about using nginx](https://docs.gunicorn.org/en/latest/deploy.html#nginx-configuration), where you can find a sample `nginx.conf` that can be placed under either `/usr/local/nginx/conf/`, `/etc/nginx/`, or `/usr/local/etc/nginx/`. [The nginx docs](https://nginx.org/en/docs/) include instructions to [configure a proxy](https://nginx.org/en/docs/beginners_guide.html#proxy) and [control nginx](https://nginx.org/en/docs/beginners_guide.html#control).

If you would like to set up a systemd service to handle this process, [this tutorial can help](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04#step-4-configuring-gunicorn). It also includes [more information about proxying with nginx](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04#step-5-configuring-nginx-to-proxy-requests).