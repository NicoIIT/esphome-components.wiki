Supporting a new Physical Remote or Android Phone application means the following:
* Translate a `BleAdvGenCmd` (which is the standard command used in our components) into a `BleAdvEncCmd` (which is the corresponding command used by the protocol of the Remote or the Application). This is needed as the command code are different for each protocol, as well as how the args are used. This is done by an implementation of a `BleAdvTranslator` using C++ code generation from a Python definition.
* Encode / Decode a `BleAdvEncCmd` from / into a buffer (base of BLE ADV Message). This is also specific to an application, but generic for all the commands, done by an implementation of a `BleAdvEncoder` in C++ directly, and a definition in Python.

# The Translator

## Global view
The translators are defined in Python in ble_adv_handler/translator.py. A basic example is as follow:
``` python
    FullTranslator('default_translator_remote', 'base', [
        Trans(LightCmd(CT.ON), EncCmd(0x08)),
        Trans(LightCmd(CT.OFF), EncCmd(0x06)),
        Trans(LightCmd(CT.TOGGLE, 1), EncCmd(0x13)),
        Trans(LightCmd(CT.LIGHT_CWW_COLD_WARM).arg0(0).arg1(0.1), EncCmd(0x10)).no_direct(), # night mode
        Trans(LightCmd(CT.LIGHT_CWW_WARM), EncCmd(0x0A)).copy_arg0().no_direct(), # K+ 
        Trans(LightCmd(CT.LIGHT_CWW_WARM), EncCmd(0x0B)).copy_arg0().no_direct(), # K-
        Trans(LightCmd(CT.LIGHT_CWW_DIM), EncCmd(0x02)).copy_arg0().no_direct(), # B+
        Trans(LightCmd(CT.LIGHT_CWW_DIM), EncCmd(0x03)).copy_arg0().no_direct(), # B-
        Trans(LightCmd(CT.LIGHT_CWW_COLD_WARM), EncCmd(0x07)).no_direct(), # CCT / brightness Cycle
    ]),

```
It is composed of an `id` 'default_translator_remote' used to be referenced by the codec definition, and a list of individual command translators. Each of these individual command translators will be translated into C++ software, for example this will produce the following C++ translator:
```cpp
// Generated Translators - GENERATED FILE: DO NOT EDIT NOR COMMIT
#include "ble_adv_handler.h"
namespace esphome {
namespace ble_adv_handler {

class BleAdvTranslator_default_translator_remote: public BleAdvTranslator_base
{
public:
  bool g2e_cmd(const BleAdvGenCmd & g, BleAdvEncCmd & e) const override {
    if ((g.cmd == CommandType::ON) && (g.ent_type == EntityType::LIGHT) && (g.ent_index == 0)) { e.cmd = 0x08; return true; }
    if ((g.cmd == CommandType::OFF) && (g.ent_type == EntityType::LIGHT) && (g.ent_index == 0)) { e.cmd = 0x06; return true; }
    if ((g.cmd == CommandType::TOGGLE) && (g.ent_type == EntityType::LIGHT) && (g.ent_index == 1)) { e.cmd = 0x13; return true; }
    return BleAdvTranslator_base::g2e_cmd(g, e);
  }
  bool e2g_cmd(const BleAdvEncCmd & e, BleAdvGenCmd & g) const override {
    if ((e.cmd == 0x08)) { g.cmd = CommandType::ON; g.ent_type = EntityType::LIGHT; g.ent_index = 0; return true; }
    if ((e.cmd == 0x06)) { g.cmd = CommandType::OFF; g.ent_type = EntityType::LIGHT; g.ent_index = 0; return true; }
    if ((e.cmd == 0x13)) { g.cmd = CommandType::TOGGLE; g.ent_type = EntityType::LIGHT; g.ent_index = 1; return true; }
    if ((e.cmd == 0x10)) { g.cmd = CommandType::LIGHT_CWW_COLD_WARM; g.ent_type = EntityType::LIGHT; g.ent_index = 0; g.args[0] = 0; g.args[1] = 0.1f; return true; }
    if ((e.cmd == 0x0A)) { g.cmd = CommandType::LIGHT_CWW_WARM; g.ent_type = EntityType::LIGHT; g.ent_index = 0; g.args[0] = e.args[0]; return true; }
    if ((e.cmd == 0x0B)) { g.cmd = CommandType::LIGHT_CWW_WARM; g.ent_type = EntityType::LIGHT; g.ent_index = 0; g.args[0] = e.args[0]; return true; }
    if ((e.cmd == 0x02)) { g.cmd = CommandType::LIGHT_CWW_DIM; g.ent_type = EntityType::LIGHT; g.ent_index = 0; g.args[0] = e.args[0]; return true; }
    if ((e.cmd == 0x03)) { g.cmd = CommandType::LIGHT_CWW_DIM; g.ent_type = EntityType::LIGHT; g.ent_index = 0; g.args[0] = e.args[0]; return true; }
    if ((e.cmd == 0x07)) { g.cmd = CommandType::LIGHT_CWW_COLD_WARM; g.ent_type = EntityType::LIGHT; g.ent_index = 0; return true; }
    return BleAdvTranslator_base::e2g_cmd(e, g);
  }
};

} // namespace ble_adv_handler
} // namespace esphome
```
## Individual Command Translator: `Trans`
Each Individual command translator is composed of 3 parts:
* Conditions on the Generic Command: python class `GenCmd`, specialized by `ContCmd` (Controller), `LightCmd`(Light), `FanCmd`(Fan), `AllCmd`(All entities)
* Conditions on the Encoder Command: python class `EncCmd`
* Actions (copy / multiply): python class `Trans`

Let's take a basic example:
```python
Trans(LightCmd(CT.ON), EncCmd(0x08))
```
Here the translator is simply translating a Light Command (ON) into an Encoder command (cmd code 0x08)

A more complex example:
```python
Trans(FanCmd(CT.FAN_ONOFF_SPEED).arg1(6), EncCmd(0x31).param(32)).copy_arg0()
```
This translator will translate a Fan Speed Command that verifies the conditions (arg1 == 6) into an Encoder with cmd code 0x31 and param 0x20, and copies the arg0 from one command into the other. In the details it will generate the following:
```cpp
// generic -> encoder
    if ((g.cmd == CommandType::FAN_ONOFF_SPEED) && (g.ent_type == EntityType::FAN) && (g.ent_index == 0) && (g.args[1] == 6)) { e.cmd = 0x31; e.param1 = 32; e.args[0] = g.args[0]; return true; }

// encoder -> generic:
    if ((e.cmd == 0x31) && (e.param1 == 32)) { g.cmd = CommandType::FAN_ONOFF_SPEED; g.ent_type = EntityType::FAN; g.ent_index = 0; g.args[0] = e.args[0]; g.args[1] = 6; return true; }
```
Note that the condition (g.arg1 == 6) on the generic command is converted into an action (g.arg1 = 6;) on the reversed way.

The `copy_arg0` is one of the numerous available commands to process actions for the available `attr` in (`param`, `arg0`, `arg1`, `arg2`):
```python
copy_<attr>()                      # Copies 'attr' from generic to encoder
copy_<attr_g>_to_<attr_e>()        # Copies 'attr_g' from generic to 'attr_e' in encoder
multi_<attr>(factor)               # Multiplies 'attr' by 'factor' from generic and copies the result to 'attr' encoder
multi_<attr_g>_to_<attr_e>(factor) # Multiplies 'attr_g' by 'factor' from generic and copies the result to 'attr_e' encoder
```
The 'Multiply' is transformed into 'Divide' automatically in the reverse way encoder -> generic.

Special functions:
* `no_direct`: specifies that no command translator will be generated for the generic -> encoder way (g2e). This is used for shortcut buttons on phone App or physical remotes that are using different encoder command code for the same generic function with hard coded values and that may conflict with the main generic function
* `no_reverse`: specifies that no command translator will be generated for the encoder -> generic way (e2g). This is used for Fan Speed command for instance in order to adapt to the 3 or 6 level speed both supported by the framework but only one of those mode is usually supported by the app.

## Generic Command: `CmdBase`
This command cannot be used as such, it is implemented by `EncCmd` and `GenCmd`.

Still it has common properties and functions to specify conditions on the commands:
```python
* param(val) / arg0(val) / arg1(val) / arg2(val) # functions will specify the hard coded values of a command as condition in one way and as action in the other way (see above).
* <attr>_min(val) / <attr>_man(val) # arg0_min for example, will specify a min / max condition to be verified.
```

Some actions can also be specified to preliminary transform (or finalize in the reverse way) the values before their handling by some `Trans` actions:
```python
* inv_<attr>(val)    # will perform a (val - attr) transformation
* multi_<attr>(val)  # will perform a multiply transformation / a divide in the other way
* modulo_attr(val)   # will perform a ' % val' action
```

There are 3 different ways to perform a multiply that are exactly equivalent (transform arg0 from 0->1 in gen command into 0->255 in enc command):
```python
Trans(LightCmd(CT.LIGHT_RGB_DIM).multi_arg0(250), EncCmd(0xC8)).copy_arg0()
Trans(LightCmd(CT.LIGHT_RGB_DIM), EncCmd(0xC8)).multi_arg0(250)
Trans(LightCmd(CT.LIGHT_RGB_DIM), EncCmd(0xC8).multi_arg0(1.0 / 250.0)).copy_arg0()
```

And a very complex example to finish, taken from `agarce` translator:
```python
Trans(
   LightCmd(CT.LIGHT_CWW_WARM).inv_arg0(1.0).multi_arg0(1000.0),
   EncCmd(0xB7).multi_arg1(256.0).modulo_arg2(256)
).copy_arg0_to_arg1().copy_arg0_to_arg2(),
```
The following will be performed when converting the _**generic to encoder (g2e)**_ way:
* on the generic command LightCmd(CT.LIGHT_CWW_WARM):
  * inv_arg0(1.0): before any action, the inverse transformation will be applied to the arg0 param (convert WARM % to COLD % in fact)
  * multi_arg0(1000.0): multiply arg0 by 1000
* on the translator side:
  * copy_arg0_to_arg1(): the transformed generic arg0 is copied to encoder arg1
  * copy_arg0_to_arg2(): the transformed generic arg0 is (also) copied to encoder arg2
* on the encoder command EncCmd(0xB7), knowing we are on the _reversed_ way compared to what was done for the generic command:
  * multi_arg1(256.0): divide previously computed arg1 by 256.0 (as reverse)
  * modulo_arg2(256): apply a modulo on the previously computed arg2

The following will be performed when converting the _**encoder to generic(e2g)**_ way:
* on the encoder command EncCmd(0xB7):
  * modulo_arg2(256): nothing is done ( the reverse of a modulo is not something neither feasible nor meaningful..)
  * multi_arg1(256.0): multiply arg1 by 256.0
* on the translator side:
  * copy_arg0_to_arg2(): (reversed way) the transformed encoder arg2 is copied to generic arg0.
  * copy_arg0_to_arg1(): (reversed way) the transformed encoder arg1 is copied to generic arg0 
    => both values will be ADDED and the result will be copied into generic arg0
* on the generic command LightCmd(CT.LIGHT_CWW_WARM):
  * multi_arg0(1000.0): divide previously computed arg0 by 1000 (as reverse)
  * inv_arg0(1.0): the inverse transformation is applied to the previously computed arg0 param (convert COLD % to WARM % in fact)

And the resulting cpp generated software:
```cpp
  bool g2e_cmd(const BleAdvGenCmd & g, BleAdvEncCmd & e) const override {
    // ...
    if ((g.cmd == CommandType::LIGHT_CWW_WARM) && (g.ent_type == EntityType::LIGHT) && (g.ent_index == 0)) {
      e.cmd = 0xB7; 
      e.args[1] = (((1.0f - (g.args[0]))) * 1000.0f) / 256.0f;
      e.args[2] = (uint8_t)(((1.0f - (g.args[0]))) * 1000.0f) % 256;
      return true;
    }
    // ...
  }
  bool e2g_cmd(const BleAdvEncCmd & e, BleAdvGenCmd & g) const override {
    // ...
    if ((e.cmd == 0xB7)) {
      g.cmd = CommandType::LIGHT_CWW_WARM;
      g.ent_type = EntityType::LIGHT;
      g.ent_index = 0;
      g.args[0] = (1.0f - (((e.args[1]) * 256.0f + e.args[2]) / 1000.0f));
      return true;
    }
    // ...
  }

```



## Encoder Command: `EncCmd`
This is the basic class representing an encoder command `BleAdvEncCmd` used by the framework to communicate with BLE ADV encoders:
* **cmd**: uint8_t (integer 0 -> 255, corresponding to 0x00 -> 0xFF in hexa)
* **param**: uint8_t
* **arg0, arg1, arg2**: args, as uint8_t

## Generic Command: `GenCmd`
Can be specialized by `ContCmd` (Controller), `LightCmd`(Light), `FanCmd`(Fan), `AllCmd`(All entities)

This is the basic class representing a generic command `BleAdvGenCmd` used by the framework to communicate with HA Entities:
* **cmd**: enum `CommandType`, represented as `CT` in the python software
* **type**: enum `EntityType`, represented as `ET` in the python software
* **index**: uint8_t (0 for Main Light or Main Fan, 1 for Secondary Light)
* **param**: uint8_t
* **arg0, arg1, arg2**: args, as float

The **type** can be one of the following:
* ET.LIGHT: Light type, default type for `LightCmd`.
* ET.FAN: Fan type, default type for `FanCmd`.
* ET.CONTROLLER: Controller type, default type for `ContCmd`. To be used for TIMER, PAIR, UNPAIR.
* ET.ALL: ALL type, default type for `AllCmd`. Can be used for ON and OFF to target all entities.

The Generic Commands hereafter can be issued / received by the framework. If not specifed, the `param` and `argx` are not used.

### All Commands

Those commands target ALL entities, they can only be received (reverse only) by the framework.
* ON: switches ON all entities
* OFF: switches OFF all entities

### Controller Commands
* TIMER: sets a timer. `arg0` contains the number of minutes.
* PAIR: pair.
* UNPAIR: unpair. 

### Fan Specific Commands
* FAN_ONOFF_SPEED: setup the Fan Speed. If 0 the Fan is switched OFF. `arg0` contains the speed / `arg1` contains the max speed.
* FAN_DIR: setup the Fan direction. `arg0` contains either 0 for direction FORWARD, or 1 for direction REVERSE.
* FAN_OSC: setup the oscillating. `arg0` contains 0 to switch OFF, or 1 to switch ON.
* FAN_FULL: contains the whole Fan state:
  * `param`: indicators specifying what changed, see software...
  * `arg0`: the speed
  * `arg1`: 0 for direction FORWARD, 1 for direction REVERSE
  * `arg2`: 0 to switch OFF, 1 to switch ON

Those additional commands can be used in reverse only, to handle specific physical remotes commands:
* ON: switches ON the fan
* OFF: switches OFF the fan
* TOGGLE: change the state of the fan ON <-> OFF
* FAN_DIR_TOGGLE: toggles the direction.
* FAN_OSC_TOGGLE: toggles the oscillating.

### Light Specific common Commands

Those commands are used by all Light types: Binary, Cold / Warn White / RGB
* ON: switches ON the light
* OFF: switches OFF the light

Those additional commands can be used in reverse only, to handle specific physical remotes commands:

* TOGGLE: change the state of the fan ON <-> OFF

### CWW Light Specific Commands

In those commands, when a 'percentage' is specified it is always a float in between [0.0, 1.0]

* LIGHT_CWW_COLD_WARM: changes the Cold / Warm. `arg0` contains the cold percentage / `arg1` the warm percentage.
* LIGHT_CWW_COLD_DIM: changes the CT / Brightness. `arg0` contains the cold to warm percentage / `arg1` the brightness percentage.
* LIGHT_CWW_DIM: changes the Brightness. `arg0` contains the brightness percentage.
* LIGHT_CWW_WARM: changes the CT. `arg0` contains the cold to warm percentage.

Those commands are EXCLUSIVE and cannot be defined together in a translator for a same entity: LIGHT_CWW_COLD_WARM / LIGHT_CWW_COLD_DIM / (LIGHT_CWW_DIM, LIGHT_CWW_WARM)

Those additional commands can be used in reverse only, to handle specific physical remotes commands:
* LIGHT_CWW_DIM: `param` is 1 to Increase brightness, 2 to decrease it.
* LIGHT_CWW_WARM: `param` is 1 to Increase CT, 2 to decrease it.

### RGB Light Specific Commands

In those commands, when a 'percentage' is specified it is always a float in between [0.0, 1.0]

* LIGHT_RGB_FULL: changes the red/green/blue including brightness. `arg0` contains the red percentage / `arg1` the green percentage / `arg2` the blue percentage. `param` is 0.
* LIGHT_RGB_DIM: changes the Brightness. `arg0` contains the brightness percentage. `param` is 0.
* LIGHT_RGB_RGB: changes the red/green/blue. `arg0` contains the red percentage / `arg1` the green percentage / `arg2` the blue percentage. `param` is 0.

Those commands are EXCLUSIVE and cannot be defined together in a translator for a same entity: LIGHT_RGB_FULL / (LIGHT_RGB_DIM, LIGHT_RGB_RGB)


# Codec definition
An instance of encoder is defined in python 'ble_adv_handler/codec.py, for example:
```python
    "remote" : {
        "variants": {
            "v4": {
                "class": 'RemoteEncoder',
                "translator": 'default_translator_remote',
                "args": [ ],
                "ble_param": [ 0x1A, 0xFF ],
                "header": [0xF0, 0xFF],
                # 02.01.1A.0B.FF.F0.FF.00.55.8F.24.04.08.65.79
            },
        },
    }
```
The parameters are the following:
* C++ encoder instantiation:
  * class: the name of the C++ class that will be instanciated as a basis for the decoder. Here is is `ble_adv_handler::RemoteEncoder`
  * args: the parameters to be given to the encoder constructor, on top of 'encoding' and 'variant'
* translator: the id of the translator to be used (see previous chapter)
* Message parameters: (taking as example the message 02.01.1A.0B.FF.F0.FF.00.55.8F.24.04.08.65.79, See BLE ADV doc for more details on how to read messages)
  * ble_param:
    * the first param is the AD_FLag if present. Here it can be found in first section of message 02.01._1A_.
    * the second param is the data type. Here it is can be found in second section of message 0B._FF_.F0.FF.00.55.8F.24.04.08.65.79
  * header: the common part of the data section: _F0.FF_.00.55.8F.24.04.08.65.79

  At decode time, the framework will make a preliminary filtering based on those parameters. The `decode` function will be called only with the remaining data buffer 00.55.8F.24.04.08.65.79.

  At encode time the encoder will only need to encode the same data, and the framework will automatically add the header and BLE parameters.

# C++ encoder
The C++ encoder is a mandatory piece of C++ that defines encode / decode methods. It inherits from default `BleAdvEncoder` and can be used by several encoding / variants with different parameters (see previous example)

A basic one is as follow, declaration:
```cpp
#pragma once

#include "ble_adv_handler.h"

namespace esphome {
namespace ble_adv_handler {

class RemoteEncoder: public BleAdvEncoder
{
public:
  RemoteEncoder(const std::string & encoding, const std::string & variant);

protected:
  struct data_map_t {
    uint8_t press_count;
    uint32_t identifier;
    uint8_t cmd;
    uint8_t tx_count;
    uint8_t checksum;
  }__attribute__((packed, aligned(1)));

  virtual bool decode(uint8_t* buf, BleAdvEncCmd & enc_cmd, ControllerParam_t & cont) const override;
  virtual void encode(uint8_t* buf, BleAdvEncCmd & enc_cmd, ControllerParam_t & cont) const override;
  virtual std::string to_str(const BleAdvEncCmd & enc_cmd) const override;
};

} //namespace ble_adv_handler
} //namespace esphome

```

And the definition:
```cpp
#include "remotes.h"
#include "esphome/core/log.h"

namespace esphome {
namespace ble_adv_handler {

RemoteEncoder::RemoteEncoder(const std::string & encoding, const std::string & variant): BleAdvEncoder(encoding, variant) {
  this->len_ = sizeof(data_map_t);
}

std::string RemoteEncoder::to_str(const BleAdvEncCmd & enc_cmd) const {
  char ret[100];
  size_t ind = std::sprintf(ret, "0x%02X", enc_cmd.cmd);
  if (enc_cmd.args[0] != 0) {
    ind += std::sprintf(ret + ind, " - %d t.u.", enc_cmd.args[0]);
  }
  if (enc_cmd.args[1] != 0) {
    ind += std::sprintf(ret + ind, " - %s", (enc_cmd.args[1] == 0x40) ? "HOLD" : "RELEASE");
  }
  return ret;
}

bool RemoteEncoder::decode(uint8_t* buf, BleAdvEncCmd & enc_cmd, ControllerParam_t & cont) const {
  data_map_t * data = (data_map_t *) (buf);
  this->log_buffer(buf, this->len_, "Decoded");
  if (!this->check_eq(this->checksum(buf, this->len_ - 1), data->checksum, "Checksum")) return false;
  cont.tx_count_ = data->tx_count;
  cont.id_ = data->identifier;
  enc_cmd.cmd = data->cmd & 0x3F;
  enc_cmd.args[0] = data->press_count;
  enc_cmd.args[1] = data->cmd & 0xC0;
  return true;
}

void RemoteEncoder::encode(uint8_t* buf, BleAdvEncCmd & enc_cmd, ControllerParam_t & cont) const {
  data_map_t *data = (data_map_t*)(buf);
  data->tx_count = cont.tx_count_;
  data->identifier = cont.id_;
  data->cmd = enc_cmd.cmd | enc_cmd.args[1];
  data->press_count = enc_cmd.args[0];
  data->checksum = this->checksum(buf, this->len_ - 1);
  this->log_buffer(buf, this->len_, "Before encoding");
}

} // namespace ble_adv_handler
} // namespace esphome
```
# Testing

## Global Encoder check
Add the following to your ble_adv_handler:

```yaml
ble_adv_handler:
  log_raw: true
  log_command: true
  log_config: true
  check_reencoding: true
```

On each command the Scanner listens, it does the following:
* It logs each raw command received and check if it is well-formed. If not it will log a message and stop its process to avoid crashes.
* It tries to decode it with each decoder available. If it succeeds it will log:
  * The `enc` command as decoded by the codec
  * The `gen` command as translated by the Translator (UNKNOWN if the translator failed)
  * The configuration of the codec to be used by the Controller / Remote
* If the Translator succeeds:
  * a supplementary re translating of the `gen` command into a new `enc` command will be done
  * if it succeeds, this new command will be re encoded by the same codec, and with the same parameters (same config, and same tx_count / seed)
  * the encoded message will be compared to the initial raw message and the comparison result will be logged:
    * In INFO (green) if it gave the exact same BLE ADV Message: `[I][ble_adv_handler:389]: Decoded / Re-encoded with NO DIFF`
    * In ERROR (red) if there is a diff

Example of output:
```
[14:11:34][D][ble_adv_handler:345]: raw - 02.01.19.1B.03.F0.08.10.80.B8.67.E1.22.C6.F2.D3.A7.67.44.A4.9F.67.F6.B6.A2.22.8B.53.2B.2F.F0 (31)
[14:11:34][D][fanlamp_pro - v2:361]: Decoded OK - tx: 19, gen: PAIR, enc: 0x28 - param1 0x00 - args[0,0]
[14:11:34][D][ble_adv_handler:373]: Configuration Parameters:
[14:11:34]  encoding: fanlamp_pro
[14:11:34]  variant: v2
[14:11:34]  forced_id: 0xD2135C22
[14:11:34]  index: 2
[14:11:34][D][fanlamp_pro - v2:218]: UUID: '0xD2135C22', index: 2, tx: 19, enc: 0x28 - param1 0x00 - args[0,0]
[14:11:34][D][ble_adv_handler:387]: enc - 02.01.19.1B.03.F0.08.10.80.B8.67.E1.22.C6.F2.D3.A7.67.44.A4.9F.67.F6.B6.A2.22.8B.53.2B.2F.F0 (31)
[14:11:34][I][ble_adv_handler:389]: Decoded / Re-encoded with NO DIFF
```

So when you want to test a physical remote or android phone encoder, simply setup this check and press buttons, looking at the logs. If all green, you are OK, else more work is needed!

## Codecs debug_mode
In order to prevent flooding debug logs, the codecs do NOT log anything, even in DEBUG, when they fail at decoding a message, simply because it will be the case in 99% of the cases... If on each command received, each of the ~25 decoders was logging such DEBUG log, it would mean at least 24 logs each time and it would be a big mess!

Still in some cases it would be very useful in order to understand why a codec rejected a raw message, this is why it is possible to activate the `debug_mode` directly in yaml config for specific encoders:
```yaml
ble_adv_handler:
  ...
  codecs_debug_mode: ['fanlamp_pro_v3', 'remote_v4']
```
The format is `<encoding>_<variant>` (it is the id of the default codecs added at code generation time).

This will produce the following kind of logs (after the 'raw' logging) when a message is rejected by the codec:
```
[14:07:35][D][ble_adv_handler:345]: raw - 02.01.1A.0B.FF.FA.FF.00.55.8F.24.04.08.65.79 (15)
[14:07:35][D][fanlamp_pro - v3:264]: 'Data length' differs - expected: '0x18', received: '0x8'
[14:07:35][D][remote - v4:276]: 'Header' differs - expected: 'F0.FF', received: 'FA.FF'

or

[14:08:50][D][ble_adv_handler:345]: raw - 02.01.1A.0B.FF.F0.FF.00.55.8F.24.04.08.65.77 (15)
[14:08:50][D][fanlamp_pro - v3:264]: 'Data length' differs - expected: '0x18', received: '0x8'
[14:08:50][D][remote - v4:286]: Decoded - 00.55.8F.24.04.08.65.77 (8)
[14:08:50][D][remote - v4:264]: 'Checksum' differs - expected: '0x79', received: '0x77'
```

# User Defined codecs and translators
(`dev` branch only for now)

The ble_adv_manager component allows to define new translators and codecs directly in the yaml configuration, the same way they would be in python, just more verbose...:

```yaml
ble_adv_handler:
  log_raw: true
  log_command: true
  log_config: true
  check_reencoding: true
  translators:
    - id: my_translator
      extend: default_translator_flv2
      cmds:
        - gen:
            cmd: ON
            type: LIGHT
          enc:
            cmd: 0x10
        - gen:
            cmd: OFF
            type: LIGHT
          enc:
            cmd: 0x11
        - gen:
            cmd: LIGHT_CWW_COLD_WARM
            type: LIGHT
            param: 0
            arg1_min: 0.1
          enc:
            cmd: 0x21
          trans:
            - multi_arg0: 255
  codecs:
    - id: my_codec
      class: FanLampEncoderV2
      translator_id: my_translator
      args: [ [0x10, 0x80, 0x00], 0x0400, False ]
      ble_param: [ 0x19, 0x03 ]
      header: [0xFA, 0xFA]
      debug_mode: true

ble_adv_controller:
  - id: my_controller
    codec_id: my_codec

```
Here we define:
* a translator with id 'my_translator' that extends the default 'default_translator_flv2' with 3 new commands
* a codec with id 'my_codec' using settings similar to the ones of 'FanLamp_pro / v2', but using the custom translator 'my_translator' and a different header _FA.FA_

All the functions defined in the [Translator](#translator) chapter are also directly usable as properties here, `multi_arg0` and `arg1_min` are examples.

This allows a simplified approach when there is no need to define a new C++ encoder but use an existing one.

Note that `yaml` also allows definition as dictionary, so it makes things more 'compact' and I would say I prefer(especially when you have 20 translators...), but it's anyone's choice:
```yaml
      ...
      cmds:
        - {gen: {cmd: ON, type: LIGHT}, enc: {cmd: 0x10}}
        - {gen: {cmd: OFF, type: LIGHT}, enc: {cmd: 0x11}}
        - {gen: {cmd: LIGHT_CWW_COLD_WARM, type: LIGHT, param: 0, arg1_min: 0.1}, enc: {cmd: 0x21}, trans: {multi_arg0: 255}}

```
Or even:
```yaml
      ...
      cmds:
        - gen: {cmd: ON, type: LIGHT}
          enc: {cmd: 0x10}
        - gen: {cmd: OFF, type: LIGHT}
          enc: {cmd: 0x11}
        - gen: {cmd: LIGHT_CWW_COLD_WARM, type: LIGHT, param: 0, arg1_min: 0.1}
          enc: {cmd: 0x21}
          trans: {multi_arg0: 255}

```

