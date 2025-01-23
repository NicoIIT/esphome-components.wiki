Supporting a new Physical Remote or Android Phone application means the following:
* Translate a `BleAdvGenCmd` (which is the standard command used in our components) into a `BleAdvEncCmd` (which is the corresponding command used by the protocol of the Remote or the Application). This is needed as the command code are different for each protocol, as well as how the args are used. This is done by an implementation of a `BleAdvTranslator` using C++ code generation from a Python definition.
* Encode / Decode a `BleAdvEncCmd` from / into a buffer (base of BLE ADV Message). This is also specific to an application, but generic for all the commands, done by an implementation of a `BleAdvEncoder` in C++ directly, and a definition in Python.

# The Translator
The translators are defined in Python in ble_adv_handler/translator.py. A basic example is as follow:
``` python
    FullTranslator('default_translator_remote', None, [
        Trans(CT.LIGHT_ON, 0x08),
        Trans(CT.LIGHT_OFF, 0x06),
        Trans(CT.LIGHT_SEC_TOGGLE, 0x13),
        Trans(Cmd(CT.LIGHT_WCOLOR, 3, [0,0.1]), 0x10), # night mode
        Trans(Cmd(CT.LIGHT_CCT, 1), 0x0A).multi_args(1), # K+ 
        Trans(Cmd(CT.LIGHT_CCT, 2), 0x0B).multi_args(1), # K-
        Trans(Cmd(CT.LIGHT_DIM, 1), 0x02).multi_args(1), # B+
        Trans(Cmd(CT.LIGHT_DIM, 2), 0x03).multi_args(1), # B-
        Trans(Cmd(CT.LIGHT_WCOLOR, 2), 0x07), # CCT / brightness Cycle
    ]),

```
It is composed of an `id` 'default_translator_remote' used to be referenced by the codec definition, and a list of individual command translators. Each of these individual command translators will be translated into C++ software, for example this will produce the following C++ translator:
```cpp
// Generated Translators - GENERATED FILE: DO NOT EDIT NOR COMMIT
#include "ble_adv_handler.h"
namespace esphome {
namespace ble_adv_handler {

class BleAdvTranslator_default_translator_remote: public BleAdvTranslator
{
public:
  void g2e_cmd(const BleAdvGenCmd & g, BleAdvEncCmd & e) const override {
    if ((g.cmd == ble_adv_handler::LIGHT_ON)) { e.cmd = 8; }
    if ((g.cmd == ble_adv_handler::LIGHT_OFF)) { e.cmd = 6; }
    if ((g.cmd == ble_adv_handler::LIGHT_SEC_TOGGLE)) { e.cmd = 19; }
    if ((g.cmd == ble_adv_handler::LIGHT_WCOLOR) && (g.param == 3) && (g.args[0] == 0) && (g.args[1] == 0.1f)) { e.cmd = 16; }
    if ((g.cmd == ble_adv_handler::LIGHT_CCT) && (g.param == 1)) { e.cmd = 10; e.args[0] = (float)1 * g.args[0]; e.args[1] = (float)1 * g.args[1]; e.args[2] = (float)1 * g.args[2]; }
    if ((g.cmd == ble_adv_handler::LIGHT_CCT) && (g.param == 2)) { e.cmd = 11; e.args[0] = (float)1 * g.args[0]; e.args[1] = (float)1 * g.args[1]; e.args[2] = (float)1 * g.args[2]; }
    if ((g.cmd == ble_adv_handler::LIGHT_DIM) && (g.param == 1)) { e.cmd = 2; e.args[0] = (float)1 * g.args[0]; e.args[1] = (float)1 * g.args[1]; e.args[2] = (float)1 * g.args[2]; }
    if ((g.cmd == ble_adv_handler::LIGHT_DIM) && (g.param == 2)) { e.cmd = 3; e.args[0] = (float)1 * g.args[0]; e.args[1] = (float)1 * g.args[1]; e.args[2] = (float)1 * g.args[2]; }
    if ((g.cmd == ble_adv_handler::LIGHT_WCOLOR) && (g.param == 2)) { e.cmd = 7; }
  }
  void e2g_cmd(const BleAdvEncCmd & e, BleAdvGenCmd & g) const override {
    if ((e.cmd == 8)) { g.cmd = ble_adv_handler::LIGHT_ON; }
    if ((e.cmd == 6)) { g.cmd = ble_adv_handler::LIGHT_OFF; }
    if ((e.cmd == 19)) { g.cmd = ble_adv_handler::LIGHT_SEC_TOGGLE; }
    if ((e.cmd == 16)) { g.cmd = ble_adv_handler::LIGHT_WCOLOR; g.param = 3; g.args[0] = 0; g.args[1] = 0.1f; }
    if ((e.cmd == 10)) { g.cmd = ble_adv_handler::LIGHT_CCT; g.param = 1; g.args[0] = ((float)e.args[0]) / (float)1; g.args[1] = ((float)e.args[1]) / (float)1; g.args[2] = ((float)e.args[2]) / (float)1; }
    if ((e.cmd == 11)) { g.cmd = ble_adv_handler::LIGHT_CCT; g.param = 2; g.args[0] = ((float)e.args[0]) / (float)1; g.args[1] = ((float)e.args[1]) / (float)1; g.args[2] = ((float)e.args[2]) / (float)1; }
    if ((e.cmd == 2)) { g.cmd = ble_adv_handler::LIGHT_DIM; g.param = 1; g.args[0] = ((float)e.args[0]) / (float)1; g.args[1] = ((float)e.args[1]) / (float)1; g.args[2] = ((float)e.args[2]) / (float)1; }
    if ((e.cmd == 3)) { g.cmd = ble_adv_handler::LIGHT_DIM; g.param = 2; g.args[0] = ((float)e.args[0]) / (float)1; g.args[1] = ((float)e.args[1]) / (float)1; g.args[2] = ((float)e.args[2]) / (float)1; }
    if ((e.cmd == 7)) { g.cmd = ble_adv_handler::LIGHT_WCOLOR; g.param = 2; }
  }
};

} // namespace ble_adv_handler
} // namespace esphome
```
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

# User Defined codecs and translators (`dev` branch only for now)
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
            cmd: LIGHT_ON
          enc:
            cmd: 0x10
        - gen:
            cmd: LIGHT_OFF
          enc:
            cmd: 0x11
        - gen:
            cmd: LIGHT_WCOLOR
            param: 0
            arg0: 0
            arg1: 0
          enc:
            cmd: 0x21
          modifiers:
            - function: multi_args
              args: 255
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

This allows a simplified approach when there is no need to define a new C++ encoder but use an existing one.

Note that `yaml` also allows definition as dictionary, so it makes things more 'compact' and I would say I prefer, but it's anyone's choice:
```yaml
      ...
      cmds:
        - {gen: {cmd: LIGHT_ON}, enc: {cmd: 0x10}}
        - {gen: {cmd: LIGHT_OFF}, enc: {cmd: 0x11}}
        - {gen: {cmd: LIGHT_WCOLOR, param: 0, arg0: 0, arg1: 0}, enc: {cmd: 0x21}, modifiers: {function: multi_args, args: 255}}

```
Or even:
```yaml
      ...
      cmds:
        - gen: {cmd: LIGHT_ON}
          enc: {cmd: 0x10}
        - gen: {cmd: LIGHT_OFF}
          enc: {cmd: 0x11}
        - gen: {cmd: LIGHT_WCOLOR, param: 0, arg0: 0, arg1: 0}
          enc: {cmd: 0x21}
          modifiers: {function: multi_args, args: 255}

```

