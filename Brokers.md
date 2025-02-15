# About

This page serves as a register for implementation specifics. Please keep the broker list in alphabetical order.


## AWS IoT

Amazon deviates from the standard on several significant [points](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html#mqtt-differences).
Set `AtLeastOnceMax` in `mqtt.Config` to either `0` or `1` to prevent seemingly random connection errors.


## EMQ X

🛫 `ReadSlices` may encounter `mqtt: broker closed the connection (EOF); CONNECT not confirmed` during container startup shortly. The [issue](https://github.com/emqx/emqx/issues/4360) has been reported.


## Gmqtt

✅ No problems were found.


## HiveMQ

The server breaks conformance statement MQTT-3.2.2-1. Users may see the following error when CleanSession is set. The [issue](https://github.com/hivemq/hivemq-community-edition/issues/569) has been reported.

    mqtt: connection reset on protocol violation by the broker: CONNACK with session-present for clean-session request

🛫 `ReadSlices` may encounter `mqtt: broker closed the connection (EOF); CONNECT not confirmed` during container startup. The [issue](https://github.com/hivemq/hivemq-community-edition/issues/256) has been reported.


## Mosquitto

✅ No problems were found.


## VerneMQ

🛫 `ReadSlices` may encounter `mqtt: broker closed the connection (EOF); CONNECT not confirmed` during container startup shortly.

🛫 `Subscribe` may encounter `mqtt: broker failed 1 topic filters` during daemon startup shortly.

🛫 `Publish` may encounter `mqtt: broker closed the connection (EOF)` during daemon startup shortly.


## VolantMQ

Message order is not always preserved. The
[issue](https://github.com/VolantMQ/volantmq/issues/185) has been reported.