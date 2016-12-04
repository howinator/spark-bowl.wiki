# Overall spec:

1. Alexa will accept a command and send it to the Alexa API
2. The Alexa API will match the utterance to the intent.
3. The Alexa API will send a request to a Python Lambda function on AWS.
4. The Lambda function will send a packet to the Raspberry Pi.
5. The Raspberry Pi will receive the request, process it, take action, and send a response.
   - This should all happen using Go.
6. The Lambda API will send a response back to Alexa.

# Questions that need answering:

* There should be persistent storage to store when the dogs were last fed, schedule, etc. Where should that persistent storage reside?
* Should Lambda use Go as well? Apparently, you can use a python shim to run Go, but that seems almost over-engineering af.