So you want to have a second factor protecting your disk encryption key. Cool! I do that and it's great. It's also relatively easy to set up.

1. [Backup your LUKS header](https://gitlab.com/cryptsetup/cryptsetup/-/wikis/FrequentlyAskedQuestions#6-backup-and-data-recovery). Right now. Go on, I'll wait. Seriously, this step is important.

2. Run `make release initcpio && sudo make install` to install `fido2-hmac-secret` and the initcpio hooks.

3. Enrol your primary authenticator device: `fido2-hmac-secret enrol -d /dev/hidraw0 -f /tmp/0-primary-authenticator`.

4. Enrol your secondary authenticator device: `fido2-hmac-secret enrol -d /dev/hidraw0 -f /tmp/1-secondary-authenticator`. You have a secondary device, right?

5. Make backups of those files. That should be easy, given you just made a backup of your LUKS header.

6. Run `fido2-hmac-secret-add-luks-key /tmp/0-primary-authenticator.keyslot-1 /dev/your-encrypted-disk -v` and then `fido2-hmac-secret-add-luks-key /tmp/1-secondary-authenticator /dev/your-encrypted-disk -v` to add new keyslots for your authenticator-protected files.

7. Copy the files created in steps 3 and 4 to `/boot/keyfiles`, or some other static location. They need to be in their own directory. I'd recommend changing their owner to root, and setting permissions to 400.

8. In `/etc/mkinitcpio.conf`, add `fido2-hmac-secret` to `HOOKS`; noting that this **must** be before `encrypt` and after `udev`.

9. Run `keyfiles_source_dir=/boot/keyfiles mkinitcpio -c /etc/mkinitcpio.conf -g /tmp/initcpio` (changing the value of `keyfiles_source_dir` if required) to make sure your initcpio was can be generated successfully. Run `lsinitcpio /tmp/initcpio` and make sure that your keyfiles, `fido2-hmac-secret` and `libfido2` are included.

10. Run `sudo keyfiles_source_dir=/boot/keyfiles mkinitcpio -P` to regenerate your initcpio.

That's it!

There are a few other options you can set - see `mkinitcpio -H fido2-hmac-secret` for more information.

You can optionally _remove_ your existing keyslot, so you can't use your regular passphrase anymore. I'd recommend having at least one passphrase-only keyslot, with a very long passphrase written down somewhere. This is a good backup in case your authenticators are damaged. Definitely **test your primary and backup before killing any keyslot**.