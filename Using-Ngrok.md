### Why ngrok?

Ngrok is a great way to quickly and easily run a web app from your local device (PC).

In the case of Tradingview-Webhooks-Bot, it makes sense to use a tunneling service like ngrok over opening ports. (trust me its easier this way).

Simply download ngrok, here:

https://ngrok.com/download

Follow the directions to get ngrok running on your PC.

Once ngrok has successfully been configured, run `ngrok http 5000`.  The `5000` represents the default port for flask apps.  This is essentially telling ngrok to pipe whatever is happening on port 5000 of your computer to the ngrok URL.

You can now use the ngrok-generated URL the same way you would use `127.0.0.1:5000`. (sending webhooks, navigating, etc)