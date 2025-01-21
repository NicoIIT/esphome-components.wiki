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
        Trans(Cmd(CT.LIGHT_WCOLOR, 3, [0, "0.1f"]), 0x10), # night mode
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
  if (data->checksum != this->checksum(buf, this->len_ - 1)) return false;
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
}

} // namespace ble_adv_handler
} // namespace esphome
```