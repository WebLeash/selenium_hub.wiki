
# Below is the script to convert SSL Cert to GoCd Format.

_#!/bin/bash_

_base_domain="example.com"_
_le_directory="/etc/letsencrypt/live/${base_domain}"_
_working_dir="$(mktemp -d)"_
_gocd_pass="serverKeystorepa55w0rd"_


_clean_up () {_
    _rm -rf "${working_dir}"_
_}_

_# Use this to echo to standard error_
_error () {_
    _printf "%s: %s\n" "$(basename "${BASH_SOURCE}")" "${1}" >&2_
    _clean_up_
    _exit 1_
_}_

_trap 'error "An unexpected error occurred."' ERR_

_copy_cert_files () {_
    _cp "${le_directory}/fullchain.pem" "${working_dir}"_
    _cp "${le_directory}/privkey.pem" "${working_dir}"_
_}_

_convert_to_pkcs12 () {_
    _openssl_pkcs12_args=(_
        _"pkcs12"_
        _"-inkey" "${working_dir}/privkey.pem"_
        _"-in" "${working_dir}/fullchain.pem"_
        _"-export"_
        _"-out" "${working_dir}/${base_domain}.crt.pkcs12"_
        _"-passout" "pass:${gocd_pass}"_
    _)_
    _openssl "${openssl_pkcs12_args[@]}"_
_}_

_import_to_keytool () {_
    _keytool_args=(_
        _"-importkeystore"_
        _"-srckeystore" "${working_dir}/${base_domain}.crt.pkcs12"_
        _"-srcstoretype" "PKCS12"_
        _"-srcstorepass" "${gocd_pass}"_
        _"-destkeystore" "${working_dir}/keystore"_
        _"-srcalias" "1"_
        _"-destalias" "cruise"_
        _"-deststorepass" "${gocd_pass}"_
        _"-destkeypass" "${gocd_pass}"_
    _)_
    _keytool "${keytool_args[@]}"_
_}_

_install_new_keystore () {_
    _cp /etc/go/keystore /etc/go/keystore.bak_
    _mv "${working_dir}/keystore" "/etc/go/keystore"_
    _chown go:go /etc/go/keystore_
    _systemctl restart go-server_
_}_

_if (( EUID != 0 )); then_
    _error "This script requires root privileges"_
_fi_

_copy_cert_files && convert_to_pkcs12 && import_to_keytool && install_new_keystore && clean_up_