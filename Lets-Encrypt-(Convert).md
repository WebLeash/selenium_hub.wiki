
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


## Let’s go over exactly what this script is doing.

In the beginning, we set a few variables to help make our script easier to work with. We set the domain name for the certificates we want to convert and a variable that expands to the Let’s Encrypt certificate directory. We create a temporary working directory with the mktemp command and assign the value to another variable. GoCD requires all of its Java keystore passwords to be serverKeystorepa55w0rd, we set another variable to hold that value.

Next, we define a function that deletes the temporary directory when called. We use this at the end of our script to clean up after ourselves and also when any unexpected errors occur. To accomplish this second possibility, we create another function that displays an error message and cleans up before exiting. We use the trap command to call this function automatically whenever an error is raised.

Afterwards, we create the functions that do the actual conversion. The first function sets up our workspace by copying the private key and full chain certificate into the working directory. The convert_to_pkcs12 function uses openssl to join the full chain certificate file and the private key file in the combined PKCS 12 file that the keytool uses. This process requires an export password, so we use the GoCD password variable.

The next function imports the new PKCS 12 file into a Java keystore file. We import the file and provide the export password. We then supply the same password for the keystore file’s various passwords. Finally, the last function copies the new keystore file into the /etc/go directory (after backing up the old keystore), adjusts the file ownership, and restarts the GoCD server.

At the end of the script, we check that the script is being called with the appropriate permissions by checking if the effective user ID is “0”, which means “with the same permissions as root”. Then call the functions in the appropriate order to correctly convert the certificates and install the new keystore file.

When you are finished, save and close the file to continue.

Performing the Initial Conversion
Now that we have a conversion script, we should use it to perform the initial certificate conversion.

First, mark the script as executable so that it can be executed directly without calling an interpreter:

sudo chmod +x /usr/local/bin/convert_certs_for_gocd.sh
Now, call the script with sudo to perform the initial conversion, install the generated keystore file, and restart the GoCD process

sudo /usr/local/bin/convert_certs_for_gocd.sh
Because the GoCD server has to restart, the process can take some time. After the script completes, it may take another moment or two before the server is ready to listen for connections. You can watch the ports currently being used by applications by typing:

sudo watch netstat -plnt
This view will show the TCP ports that applications are currently listening on with a two second refresh rate. When GoCD starts listening to ports 8153 and 8154, the screen should look like this:

