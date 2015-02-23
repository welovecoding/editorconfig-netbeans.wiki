1. `mvn release:cleanup`

2. `mvn release:prepare -Dnbm.signing.keystore=<PATH_TO_CERT> -Dnbm.signing.keystorealias=<ALIAS> -Dnbm.signing.keystorepassword=<PASSWORD>`

3. `mvn release:perform -Dnbm.signing.keystore=<PATH_TO_CERT> -Dnbm.signing.keystorealias=<ALIAS> -Dnbm.signing.keystorepassword=<PASSWORD>`

If anything goes wrong:
`mvn release:rollback`