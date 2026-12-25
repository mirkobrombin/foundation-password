# password

Keeps passwords safe in Foundation programs: hashes them with Argon2id and checks them later.

- `Hash` turns a password into a text that holds the salt and the cost too, such as
  `$argon2id$v=19$m=19456,t=2,p=1$...$...`. Keep this text and never the password.
- `Verify` tells whether a password is `Right`, `Weak` or `Wrong`, or its hash `Unreadable`. `Weak` means that
  the password is right but the hash is from times with a lower cost: hash it again.
- `HashWith` and `VerifyWith` take another `Cost`. `Usual` is what OWASP recommends at least.
- `Pretend` takes as long as a check, for names that nobody has.

Hashes with Argon2id of other programs work, and so do those with PBKDF2 as
`$pbkdf2-sha256$i=...$salt$hash`, which are always weak. A hash that asks for more than 4 GiB is refused.

## Use

```
dependency password ^0.1.0 registry foundation
```

```foundation
import password

fn mayEnter(given String, kept String) bool {
    match password.Verify(given, kept) {
        Right: true
        Weak: true
        Wrong: false
        Unreadable: false
    }
}
```

The tests hold a hash of the reference program and one of the Python library. The package runs on Linux,
with OpenSSL.

## License

MIT OR Apache-2.0.
