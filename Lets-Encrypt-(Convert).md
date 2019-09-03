
# Below is the script to convert SSL Cert to GoCd Format.

_### #!/bin/bash_

_### base_domain="example.com"_
_### le_directory="/etc/letsencrypt/live/${base_domain}"_
_### working_dir="$(mktemp -d)"_
_### gocd_pass="serverKeystorepa55w0rd"_


_### clean_up () {_
_###     rm -rf "${working_dir}"_
_### }_

_### # Use this to echo to standard error_
_### error () {_
_###     printf "%s: %s\n" "$(basename "${BASH_SOURCE}")" "${1}" >&2_
_###     clean_up_
_###     exit 1_
_### }_

_### trap 'error "An unexpected error occurred."' ERR_

_### copy_cert_files () {_
_###     cp "${le_directory}/fullchain.pem" "${working_dir}"_
_###     cp "${le_directory}/privkey.pem" "${working_dir}"_
_### }_

_### convert_to_pkcs12 () {_
_###     openssl_pkcs12_args=(_
_###         "pkcs12"_
_###         "-inkey" "${working_dir}/privkey.pem"_
_###         "-in" "${working_dir}/fullchain.pem"_
_###         "-export"_
_###         "-out" "${working_dir}/${base_domain}.crt.pkcs12"_
_###         "-passout" "pass:${gocd_pass}"_
_###     )_
_###     openssl "${openssl_pkcs12_args[@]}"_
_### }_

_### import_to_keytool () {_
_###     keytool_args=(_
_###         "-importkeystore"_
_###         "-srckeystore" "${working_dir}/${base_domain}.crt.pkcs12"_
_###         "-srcstoretype" "PKCS12"_
_###         "-srcstorepass" "${gocd_pass}"_
_###         "-destkeystore" "${working_dir}/keystore"_
_###         "-srcalias" "1"_
_###         "-destalias" "cruise"_
_###         "-deststorepass" "${gocd_pass}"_
_###         "-destkeypass" "${gocd_pass}"_
_###     )_
_###     keytool "${keytool_args[@]}"_
_### }_

_### install_new_keystore () {_
_###     cp /etc/go/keystore /etc/go/keystore.bak_
_###     mv "${working_dir}/keystore" "/etc/go/keystore"_
_###     chown go:go /etc/go/keystore_
_###     systemctl restart go-server_
_### }_

_### if (( EUID != 0 )); then_
_###     error "This script requires root privileges"_
_### fi_

_### copy_cert_files && convert_to_pkcs12 && import_to_keytool && install_new_keystore && clean_up_