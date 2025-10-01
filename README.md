# modernize-smartcard-luks-for-Debian-13-and-cryptsetup-2.7-with-PKCS-11
Enhancement proposal: modernize smartcard-luks for Debian 13+ and cryptsetup 2.7+ with PKCS#11 native support
Description:

This ticket proposes an overhaul and update of the existing smartcard-luks integration to achieve native PKCS#11 smartcard support for unlocking LUKS encrypted volumes on Debian 13 ("Trixie") and newer, leveraging cryptsetup 2.7+ and systemd enhancements.
Background

    The original smartcard-luks project (last updated 2016) provides patched initramfs hooks and scripts for smartcard-based unlocking of LUKS volumes.

    Debian 13 ships cryptsetup 2.7.5+, which includes native PKCS#11 support, but initramfs scripts and systemd integration are still evolving.

    Current limitations include warnings during initramfs generation (ignoring unknown option 'pkcs11-uri') and fallback to passphrase prompt at boot due to incomplete PKCS#11 support in initramfs.

    Kernel modules for CCID smartcard USB readers may be missing in custom kernels commonly used, requiring transitioning to Debian’s official kernels for broad compatibility.

Objectives

    Modernize initramfs scripts (cryptopensc, local-bottom-cryptopensc) to fully support native PKCS#11 token unlocking in boot.

    Integrate smoothly with systemd-cryptenroll and cryptsetup’s new PKCS#11 functionalities for seamless hardware token unlocking.

    Provide robust fallback mechanisms using encrypted keyfiles stored on smartcards for scenarios where native PKCS#11 unlock is not available.

    Ensure compatibility with official Debian 13 kernels and packages while documenting setup steps and dependencies.

Required packages and dependencies:

bash
sudo apt install opensc pcscd pcsc-tools libccid cryptsetup systemd-cryptsetup p11-kit

    opensc, pcscd, libccid: middleware and drivers for smartcard interaction.

    cryptsetup, systemd-cryptsetup: tools with native PKCS#11 smartcard unlock support.

    p11-kit: PKCS#11 module management framework.

Typical setup procedure (based on modernized workflow):

    Erase and initialize the smartcard:

bash
pkcs15-init -E
pkcs15-init --create-pkcs15 -p pkcs15+onepin --pin 1234 --puk 4321

    Generate an RSA 2048-bit private/public key pair on the card:

bash
pkcs15-init -G rsa/2048 -i 01 -a 01 -u decrypt,sign --pin 1234

    Create and add a random keyfile to a LUKS keyslot:

bash
sudo dd if=/dev/random of=/root/rootkey bs=1 count=245
sudo chmod 600 /root/rootkey
sudo cryptsetup luksAddKey /dev/sdX /root/rootkey

    Export the public key from the smartcard:

bash
pkcs15-tool --read-public-key 01 -o public_key.pem

    Encrypt the keyfile with the public key:

bash
sudo openssl rsautl -encrypt -pubin -inkey public_key.pem -in /root/rootkey -out /root/rootkey.enc
sudo rm /root/rootkey

    Configure /etc/crypttab to use the encrypted keyfile with a custom keyscript:

text
sda2_crypt UUID=your-uuid /root/rootkey.enc luks,keyscript=decrypt_opensc

    Apply/initiate updated initramfs hooks/scripts supporting the smartcard decrypt logic.

    Update initramfs and reboot:

bash
sudo update-initramfs -u
sudo reboot

Collaboration Request

This project invites collaboration from users and maintainers to:

    Update and test initramfs hooks for Debian 13+.

    Explore integration optimizations with systemd-cryptenroll and cryptsetup.

    Provide packaging and documentation improvements.

    Share troubleshooting experiences and feature requests.

If you want, I can further help draft detailed patch notes, testing protocols, or documentation drafts to accompany this migration ticket.

Would you like me to prepare these additional materials?
