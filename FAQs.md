**Q** - Why not sign the firmware with a code signing certificate?

**A** - We did consider this option but there is one big security weakness this introduces. If the registered holder of the signing certificate is forced to give up the private key then whoever gains access to the private key could make modifications to the firmware and release it to unsuspecting users. In order to make sure this is not possible the makers of OnlyKey will generate a firmware release and provide the SHA256 hash. Then other users can compile the code and generate the same SHA256 hash demonstrating that the compiled code is the same code shown in the repository.

