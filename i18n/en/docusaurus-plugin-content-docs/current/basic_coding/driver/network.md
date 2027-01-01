---
id: network
title: Network and Wi-Fi
sidebar_position: 14
---

# Network and Wi-Fi

`NetworkInterface` defines enable/disable, connection state, and address queries. `WifiClient` extends it with Wi-Fi connection management and scanning.

## IP and MAC Addresses

`net/net.hpp` provides raw representations of IPv4 and MAC addresses:

```cpp
#include "net/net.hpp"

LibXR::IPAddressRaw ip{{192, 168, 1, 20}};
char ip_text[LibXR::IPADDR_STRLEN]{};
ip.ToString(ip_text);

LibXR::MACAddressRaw mac{{0x02, 0x00, 0x00, 0x00, 0x00, 0x01}};
char mac_text[LibXR::MACADDR_STRLEN]{};
mac.ToString(mac_text);
```

`IPAddressRaw::FromString()` and `MACAddressRaw::FromString()` parse formatted strings. Validate format and range before passing untrusted text.

## NetworkInterface

```cpp
class NetworkInterface
{
 public:
  virtual bool Enable() = 0;
  virtual void Disable() = 0;
  virtual bool IsConnected() const = 0;
  virtual IPAddressRaw GetIPAddress() const = 0;
  virtual MACAddressRaw GetMACAddress() const = 0;
};
```

The interface describes common network state only. Activation, DHCP, reconnection, and underlying device lifetime are handled by each backend.

## WifiClient

`WifiClient::Config` carries SSID, password, security type, DHCP selection, and optional enterprise authentication and static IP configurations.

```cpp
LibXR::WifiClient::Config config{};
std::snprintf(config.ssid, sizeof(config.ssid), "%s", "MyAP");
std::snprintf(config.password, sizeof(config.password), "%s", "password");
config.security = LibXR::WifiClient::Security::WPA2_PSK;
config.use_dhcp = true;
```

Key methods:

```cpp
virtual WifiError Connect(const Config& config) = 0;
virtual WifiError Disconnect() = 0;
virtual WifiError Scan(ScanResult* out_list,
                       size_t max_count,
                       size_t& out_found) = 0;
virtual int GetRSSI() const = 0;
```

`Scan()` writes results into the caller-provided array and returns the count in `out_found`. `WifiError` distinguishes connection timeout, authentication failure, DHCP failure, missing SSID, invalid config, and hardware failure.

Enterprise authentication and static IP configs are attached via pointers on `Config`; keep those objects and strings alive while the backend reads them.

## Platform Backends

- `ESP32WifiClient` (`driver/esp/esp_wifi_client.hpp`): derives from `WifiClient` and is compiled only when one of the following ESP-IDF configuration macros is enabled:
  - `CONFIG_ESP_WIFI_ENABLED`
  - `CONFIG_ESP_HOST_WIFI_ENABLED`
  - `CONFIG_ESP_WIFI_REMOTE_ENABLED`
- Because the ESP-IDF STA and default `netif` are global singletons, keep at most one active `ESP32WifiClient` instance per process and do not call blocking control methods (`Enable`, `Disable`, `Connect`, `Disconnect`, `Scan`) from inside an ESP-IDF default `esp_event` loop callback.
