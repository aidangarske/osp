`wolfProvider/hostap/hostap-hostap_2_11-wolfprov.patch` adds support for
testing hostap `hostap_2_11` with non-FIPS wolfProvider. It points the
legacy provider load in `src/crypto/crypto_openssl.c` at `libwolfprov` and
makes the `crda` call in `tests/hwsim/vm/inside.sh` non-fatal (`|| true`).

`wolfProvider/hostap/hostap-hostap_2_11-wolfprov-fips.patch` is the FIPS
variant, one patch for both wolfCrypt FIPS v5.2.4 and v7. It includes the
changes above and also:

- loads `libwolfprov` when hostapd and wpa_supplicant start;
- makes the WPA2-Enterprise test helper use hostapd's own EAP server,
  because RADIUS needs MD5;
- gives `ap_wpa2_psk` and `ap_wpa2_ptk_rekey` a 16-character passphrase.
  FIPS v5.2.4 refuses PBKDF2 passwords under 14 bytes, so the original
  10-character passphrase fails there (`Error in pbkdf2_sha1()`);
- removes the 15 hwsim tests listed below.

Results with wolfProvider 1.2.2, replace-default:

| Tests | FIPS v5.2.4, OpenSSL 3.0.22 | FIPS v7, OpenSSL 3.5.5 |
|---|---|---|
| `ap_open`, `ap_wpa2_psk_disable_enable`, `sae_password_id_only`, `discovery` | pass | pass |
| `ap_wpa2_eap_tls`, `ap_wpa2_eap_psk`, `ap_wpa2_eap_ttls_eap_gtc`, `ap_wpa2_eap_peap_eap_tls`, `ap_wpa2_eap_peap_eap_gtc`, `ap_wpa2_eap_fast_gtc_auth_prov` | pass | pass |
| `ap_wpa2_psk`, `ap_wpa2_ptk_rekey`, `ap_wpa2_eap_fast_missing_pac_config` | pass | pass |

With `WOLFPROV_FORCE_FAIL=1` hostapd and wpa_supplicant do not start on
either module, so no test runs.

Removed tests. Each fails on both modules when it is put back:

| Test | Algorithm not in the FIPS set |
|---|---|
| `ap_cipher_tkip` | TKIP: RC4, HMAC-MD5 key MIC |
| `ap_wpa_ptk_rekey` | WPA1 with TKIP: RC4, HMAC-MD5 key MIC |
| `ap_wpa2_eap_ttls_mschapv2` | MSCHAPv2: MD4, DES |
| `ap_wpa2_eap_peap_eap_mschapv2` | MSCHAPv2: MD4, DES |
| `ap_wpa2_eap_fast_mschapv2_unauth_prov` | MSCHAPv2: MD4, DES |
| `ap_wpa2_eap_ttls_eap_md5` | MD5 |
| `ap_wpa2_eap_fast_pac_file` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_binary_pac` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_binary_pac_errors` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_text_pac_errors` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_pac_truncate` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_pac_refresh` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_pac_lifetime` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_server_oom` | MSCHAPv2 inner method: MD4, DES |
| `ap_wpa2_eap_fast_prov` | MSCHAPv2 inner method: MD4, DES |

`wolfProvider/hostap/hostap-main-wolfprov.patch` is the equivalent non-FIPS
patch for hostap `main`. It points the default and legacy provider loads in
`src/crypto/crypto_openssl.c` and the `pkcs11` provider load in
`src/crypto/tls_openssl.c` at `libwolfprov`, and makes the same `crda` call
non-fatal.
