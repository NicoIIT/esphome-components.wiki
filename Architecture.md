# Global View

There are 3 ESPHome components:
## ble_adv_handler

The main component containing most of the technical framework, it is unique. The main class is `BleAdvHandler`, it handles the following roles:
* Interaction with ESP32 BLE ADV Stack: it is the only class interacting with this stack.
* Orchestration of the flows, registering:
  * The `BleAdvDevice`s: controllers or remotes to which it can publish commands
  * The `BleAdvEncoder`s: codecs used to encode / decode BLE ADV messages for a given encoding / variant corresponding to a given Application Type or Remote Type
* Advertisement: called by controllers with BLE ADV messages to be published, handling sequencing and concurrency.
* Scanner: the `BleAdvHandler`continuously listens to BLE ADV Messages emitted by other devices, decodes them if possible and sends the decoded `BleAdvGenCmd` to the registered `BleAdvDevice`s if they have the relevant config.

## ble_adv_controller

The component representing a Controller linked to a single physical device, itself composed of a Fan and / or one or several Lights. It is implemented by class `BleAdvController`, handling the following roles:
* Registration of Entities, inheriting from:
  * the ESPHome corresponding based entities (`fan::Fan`, `light::LightState`), allowing to interact with HA (receive command, aka `Call`, and publish state)
  * the `BleAdvEntity` based entity registered by the controller, implemented by `BleAdvFan`, `BleAdvLightBinary`, `BleAdvLightRGB` and `BleAdvLightCww`, allowing to send command / receive state (as `BleAdvGenCmd`) from / to the Controller
* Registration of all the Encoder(s) to be used to convert the `BleAdvGenCmd` into a one or several `BleAdvParam` message.

## ble_adv_remote

The component representing a Physical Remote. The `BleAdvHandler` Scanner sends it `BleAdvParam` message it decoded, resulting in the following process:
* convert Toggles actions into On / Off actions
* re publish the commands to registered controllers in either Controlling (the controller will emit the corresponding `BleAdvParam` and update HA state) or Publishing (only update HA state) mode


# Emitting Commands
The whole process is controlled by the `BleAdvHandler`, which has a unique class instance in order to ensure what is sent to the ESP32 BLE stack is controlled in a unique way even if there are several controllers requesting to publish messages at the same time. `BlAdvHandler` is in charge of gathering all requests coming, organize them and ensure they are published as fast as possible to the ESP32 BLE stack. It is the only class communicating with the ESP BLE Stack.

When an Entity class is receiving a request from Home Assistant, the following is performed:
* The entity converts the request into a standardized `BleAdvGenCmd` and asks its linked controller to process it.
* The controller finds the relevant encoder to be used as per its configuration and asks it to build the message(s) corresponding to the command. There can be several messages, as in case of encoding for all variants.
* The controller puts the messages built in its processing queue, potentially discarding previous messages of the same type that would be pending in the processing queue.
* The controller is dequeuing the processing queue, for each message or group of messages:
  * it requests the `BleAdvHandler` to start advertising the message(s)
  * it requests the `BleAdvHandler` to stop advertising the message(s) after a given duration which can be:
    * the minimum `duration` if there are other messages pending in the queue
    * the maximum `max_duration` if there is no other message after those ones
* On start advertising request the `BleAdvHandler` puts the message(s) in its sequential queue and processes them:
  * Each message is advertised for a given short base `seq_duration` (setup by the controller)
  * Once this duration is expired, the advertising is stopped, the message is put back at the end of the queue and the next message in the queue starts to be advertized. All messages in the processing queue are then advertized sequentially allowing several controllers to emit messages "simultaneously", (in fact repeatedly by dedicated sequence)
  * In case there is only one message in the sequential queue, the advertising is not stopped until it effectively receives a stop advertising request.
* On stop advertising request for a given message, the `BleAdvHandler` removes the message from its sequential queue.

This command flow ensures:
* that the controller is emiting only one command at a time to target its controlling device, and let it control the global emitting duration
* that several controllers can process commands at the same time

# Scanning Commands
The `BleAdvHandler` continuously listen to incoming BLE ADV message, registering the ESP32 GAP Event interface to `BleAdvHandler::gap_event_handler` callback. When called, this callback put the raw message in a sequencing queue, that is processed in the global `BleAdvHandler::loop`.

The loop (standard ESPHome method called regularly) then processes the messages by trying to decode it with each registered `BleAdvEncoder`, extracting the `BleAdvGenCmd` and the config and publishing it to each `BleAdvDevice` (controller or remote) having the same config.

Each `BleAdvDevice` is then processing the message:
* The Controllers publish the change of state to HA
* The Remote publish to their controlling device in the requested mode

Controllers then publish the `BleAdvGenCmd` to their registered Entities, that converts it to `Call`s that are executed, resulting in:
* HA State updated accordingly
* If in controlling mode, `BleAdvGenCmd` rebuild and emmitted
