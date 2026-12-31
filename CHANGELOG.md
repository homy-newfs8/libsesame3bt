# Changelog

## [v0.60.0] 2026-12-31
- libsesame3bt is now available as a component for both PlatformIO (pioarduino) and ESP-IDF.
- Stability improvements.
- Breaking change (libsesamebt-core related)
	- The compiler flag `USE_FRAMEWORK_MBEDTLS_CMAC` has been removed. It is no longer necessary to specify this flag in environments where MBEDTLS CMAC is already included.
	- If you are using an environment where MBEDTLS is available but CMAC is not included, please specify the compiler option `-DUSE_BUNDLED_MBEDTLS_CMAC`.

## [0.50.0] 2026-08-23
- Major change
	- Update libsesame3bt-core version to 0.50.0
	- Remove `state_t::connect_failed`. If the connection fails, the state will transition to `idle`.
	- Remove `get_setting()`. Use `set_setting_callback()` instead.
	- The state changes to `state_t::active` as soon as authentication is complete. Previously, the state change was deferred until both the status and settings were received.
	- Properly handle disconnection.
		- Add `state_t::disconnecting`. This state will be used when `disconnect()` is called. BLE library cleanup will be performed in this state. Please wait until the state changes to "idle" before the next connection.

## [0.34.0] 2026-08-15
- Bump libsesame3bt-core version to v0.19.0

## [0.33.3] 2026-08-08
- Bump libsesame3bt-core version to v0.18.3 (Bot2/3, Bike2 fix)

## [0.33.2] 2026-07-23
- Bump libsesame3bt-core version to v0.18.2 (sesame_bot_3 support)

## [0.33.1] 2026-06-30
- Bump libsesame3bt-core version to v0.18.1

## [0.33.0] 2026-05-31
- API Changes
	- Add `scaled_voltage2` and `extra` to `History` (Client).
	- Change return type of `request_status()` to `bool` (was `void`)
	- Add symbols to `model_t`: `open_sensor_2`, `sesame_touch_2`, `sesame_touch_2_pro`, `sesame_face_2`, `sesame_face_2_pro`, `sesame_face_2_ai`, `sesame_face_2_pro_ai`, `sesame_bot_3`

## [0.32.0] 2026-04-11
- Bump NimBLE version for recent platform compatibility.
- Remove useless const modifier from click()
- Debug output on ESP-IDF available.

## [0.31.0] 2026-01-03
- Add optional model parameter to `SesameClient::Status::voltage_to_pct()`.
- Add some voltage conversion functions to `SesameClient::Status`.

## [0.30.1] 2025-12-13
- Do not drop UUID history tag with extra data. Extra data is not handled yet (may be battery voltages).
- Forbit command with uuid tag on OS2 devices.
- Add Face AI models to `Sesame::model_t`.

## [0.30.0] 2025-11-05
- Add `SesameClient::lock(history_tag_type_t, UUID)` and `unlock`. Enable pretending recent Touch / Face / Remote devices.
- Add `SesameClient::is_key_set()`.
- `connect()` / `connect_async()` will fail if not is_key_set.

## [0.29.0] 2025-10-25
- add `is_clutch_failed()` to Status.
- Bump libsesame3bt-core version to v0.15.0.
- Remove needless on connect retry.

## [0.28.0] 2025-09-15
- Add SesameClient::begin(const NimBLEUUID&, Sesame::model_t). With SESAME OS3 devices, no need to specify BLE Address
(BLE Address can be calculated from UUID).
- Fix Remote, Bot 2 battery voltage (was doubled)
- Support Bike 2.
- Support 2025 Aug firmware of Bot 2 / Bike 2 (lock status is supported)
- Status::motor_status() is only for SESAME bot (not Bot 2 and other devices)
- Status::stopped() is not meaningful for SESAME 3 / SESAME 4

## [0.27.0] 2025-09-06
- Add SesameClient::Status::is_critical() (Reflect SESAME 5 is_critical flag)

## [0.26.0] 2025-08-09
- Supports Arduino ESP32 3.x in addition to 2.x.
- Bump NimBLE Arduino version to 2.3.3

### Note
- SesameClient::set_keys() should not be called with `nullptr` as an argument. Older documentation and example code incorrectly used `nullptr`.
When using with SESAME5 or later, specify `""` for the pk_str parameter instead.

## [0.25.0] 2025-06-08
- Support SESAME Face / SESAME Face Pro

### Important changes
- SESAME history specification has changed (May 2025). `struct History` has been modified to handle the new spec history in the history callback.
	- Added `trigger_type` member.
	- Maximum tag string length increased to 32 (Hexstring of UUID).
	- If `trigger_type` has a value, the `tag` string will be a UUID (128-bit) hex string.
- The tag parameter handling in `lock()`/`unlock()`/`click()` is unchanged. Specified string is passed to SESAME as is.

## [0.24.2] 2025-05-31
- Bump libsesame3bt-core version to v0.10.0

## [0.24.1] 2025-05-10
- Disable automatic exchangeMTU on connect (Caused connection instability on vanilla ESP32).
	(Later version of this library may handle MTU exchange properly.)

## [0.24.0] 2025-04-05
### Important changes
- `disconnect()` is no longer called automatically (from a callback) when disconnected by a peer, because it was also calling NimBLE::disconnected() from the callback, which made it unstable.
	- After you detect a disconnection, call `disconnect()` from outside the callback. You can detect the disconnection by checking the `get_state()` value.

### Feature added
- Added the function `connect_async()` and `start_authenticate()` to connect asynchronously.
- `SesameClient::state_t` symbols added for async connection state detection.
- See example/interactive for connecting asynchronously.

### Others

- Bump NimBLE-Arduino version to 2.2.3

## [0.23.0] 2025-02-22

- Bump libsesame3bt-core version to 0.9.0
- example/interactive modified
	- request history on every status reported
	- revert click(tag)
	- add click() (run default script)
	- add request history

## [0.22.0] 2025-1-31
- `SesameClient::get_ble_client()` added.
- Bump Nimble-Arduino version to 2.2.1.

## [0.21.0] 2024-12-29

### Breaking change and bug fix
- rename `SesameClient::set_connect_timeout_sec()` to `set_connect_timeout()`, and timeout resolution changed from seconds to milliseconds (not properly handled from 0.20.0).

## [0.20.1] 2024-12-29

- bump libsesame3bt-core version to 0.8.0

## [0.20.0] 2024-12-28

- Dependent library NimBLE-Arduino version bumped to 2.1.2 (released version).

## [0.19.0] 2024-11-03

### Breaking changes

- Dependent library NimBLE-Arduino version bumped to 2.x (under development).
	To use stable version of NimBLE-Arduino (1.14.x), keep using 0.18.0.
- The resolution of the scan_duration parameter of `SesameScanner::scan()` and `scan_async()` has been changed to millseconds (aligned to NimBLE-Aruduino API).

## [0.18.0] 2024-09-14

- Support SESAME Bot 2
- Example repeat_scan added

### Breaking changes

- click() (for Bot) parameter changed from string_view to optional<uint8_t>. History TAG support removed.


## [0.17.0] 2023-04-28

- Support SESAME Touch / Bike2 / Open Sensor (Tested on Touch only).
- Add `request_status()` (handled on some devices: SESAME 5 seems not handle).
- Add interactive example.

## [0.16.0] 2023-04-01

- Update libsesame3bt-core (v0.5.0)

## [0.14.0] 2023-03-24

- Update libsesame3bt-core library (v0.3.0)
- Some interface accept std::string_view instead of const char *, but usage is almost same.

## [0.13.0] 2023-03-23

- Update libsesame3bt-core library

## [0.12.0] 2023-03-13

### Major changes

- Split platform independent part to `libsesame3-core` library.

## [0.11.0] 2023-09-30

### Major changes

- Make `SesameInfo` fields to const.
- Change field name `SesameInfo::advertizement` to `SesameInfo::advertised_device`.
- `SesameScanner` can retrieve correct UUID from Touch / Touch PRO devices (However operations are not supported as before).

### Minor changes

- Parsing BLE advertisement/name functionality to public static function `SesameScanner::parse_advertisement()`.
- `lock()`, `unlock()`, `click()` will not crash when nullptr passed.

## [0.10.0] 2023-09-23

### Function added

- History reading method `request_history()` added. See by_address example for usage.

### Minor changes

- Change maximum tag size of SESAME 5 / SESAME 5 PRO to 29 (was 30)
- Do not send extra null bytes following the command tag on OS3.
- Fixed an issue operations cannot continue after received (and ignored) a long packet.

## [0.9.0] 2023-09-14 (A.R.E.)

### Major changes

- SESAME 5 / SESAME 5 PRO support added
	- Added new values to `Sesame::model_t`
- Unified the callback for SESAME Lock and SESAME bot
	- Removed `SesameClient::set_bot_status_callback()`
- Removed retrieve setting APIs from `SesameClient::Status`
- Added `SesameClient::LockSetting` and `SesameClient::BotSetting`
- Updated battery remaining percentage calculation table (align to SDK 3.0)

## [0.8.0] 2023-08-11

### Function added

- add `set_connect_timeout_sec(uint8_t timeout)` to set BLE connection timeout. Default is 30s.

## [0.7.0] 2023-07-20

### Minor changes

- #include filename fix in `Sesame.h`. Thanks @felidae for pointing out!

## [0.6.0] 2023-03-18

### Minor changes

- Bump NimBLE-Arduino version to 1.4.*
- Project structure changed, build example and test in one repository
	- libsesame3bt-dev project has been closed

## [0.5.0] 2022-09-10

### Major changes

- Fix fatal error on `SesameClient::disconnect()`.
- `SesameClient::Status::battery_pct()`, `SesameClient::BotStatus::battery_pct()` added.
- Delete internal `NimBLEClient` object on `SesameClient::disconnect()`. You can re-initialize NimBLE stack while disconnected.

### Minor changes

- constant `SesameClient::MAX_CMD_TAG_SIZE` moved to public.
- `util::truncate_utf8()` for not-null-terminated string added.

## [0.4.0] 2022-07-16

### Major changes

- Use std::byte instead of uint8_t, some public interfaces are affected.

## [0.3.0] 2022-06-11

### Major changes

- SESAME bot support.
- (use `SesameClient::set_bot_status_callback()` to set callback)

### Minor changes

- `SesameClient::get_state()` added.

## [0.2.0] 2022-05-20

### Major changes

- SESAME Cycle (SESAME 3 bike) support

### Minor changes

- `SesameClient::get_model()` added.
- `SesameClient::connect(int retry)` default retry count to 0 (was 3).
- SesameClient state transition changed: authenticating -> idle when authentication failure message received (implies disconnect).
- Member `NimBLEAdvertisedDevice& advertisement` added to `SesameInfo`.
- Public empty constructor deleted from `SesameInfo` .

### Environment changes

- Sample codes use stable platform framework `espressif32`.
