# Known Issues

Here you will find a list of common issues and ways to help you fix them or debug the problem. Failing that feel free to submit an [issue](https://github.com/SavageCore/PerWorldResourcePack/issues) describing the issue.

## Index
1. [Stuck at 100%](#stuck-at-100)

## Stuck at 100%

![Making Request... 100%](https://lut.im/z0n0gNWmPX/yTeGsD1tK32QQGif)

Upon login or world switch users are stuck on a screen saying `Making Request... 100%`

Likely an issue with where you are hosting the texture pack. Firstly, make sure it is a direct download link.

May also be an SSL issue, users will see output similar to this in the games console

```
[16:20:00] [Downloader 0/INFO]: [STDERR]: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.Alerts.getSSLException(Alerts.java:192)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.SSLSocketImpl.fatal(SSLSocketImpl.java:1917)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.Handshaker.fatalSE(Handshaker.java:301)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.Handshaker.fatalSE(Handshaker.java:295)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.ClientHandshaker.serverCertificate(ClientHandshaker.java:1471)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.ClientHandshaker.processMessage(ClientHandshaker.java:212)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.Handshaker.processLoop(Handshaker.java:936)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.Handshaker.process_record(Handshaker.java:871)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.SSLSocketImpl.readRecord(SSLSocketImpl.java:1043)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.SSLSocketImpl.performInitialHandshake(SSLSocketImpl.java:1343)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1371)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1355)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.net.www.protocol.https.HttpsClient.afterConnect(HttpsClient.java:563)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.net.www.protocol.https.AbstractDelegateHttpsURLConnection.connect(AbstractDelegateHttpsURLConnection.java:185)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.net.www.protocol.http.HttpURLConnection.getInputStream0(HttpURLConnection.java:1511)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.net.www.protocol.http.HttpURLConnection.getInputStream(HttpURLConnection.java:1439)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.net.www.protocol.https.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:254)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at ol$1.run(SourceFile:143)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at java.lang.Thread.run(Thread.java:745)
[16:20:00] [Downloader 0/INFO]: [STDERR]: Caused by: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.validator.PKIXValidator.doBuild(PKIXValidator.java:387)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.validator.PKIXValidator.engineValidate(PKIXValidator.java:292)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.validator.Validator.validate(Validator.java:260)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.X509TrustManagerImpl.validate(X509TrustManagerImpl.java:324)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.X509TrustManagerImpl.checkTrusted(X509TrustManagerImpl.java:229)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.X509TrustManagerImpl.checkServerTrusted(X509TrustManagerImpl.java:124)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.ssl.ClientHandshaker.serverCertificate(ClientHandshaker.java:1453)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	... 18 more
[16:20:00] [Downloader 0/INFO]: [STDERR]: Caused by: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.provider.certpath.SunCertPathBuilder.build(SunCertPathBuilder.java:145)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.provider.certpath.SunCertPathBuilder.engineBuild(SunCertPathBuilder.java:131)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at java.security.cert.CertPathBuilder.build(CertPathBuilder.java:280)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	at sun.security.validator.PKIXValidator.doBuild(PKIXValidator.java:382)
[16:20:00] [Downloader 0/INFO]: [STDERR]: 	... 24 more
```

In this case the texture pack was being served over SSL and the certificate was from [Let's Encrypt](https://letsencrypt.org/) whose root cert (IdenTrust) was not added to Java until [8u101](https://bugs.openjdk.java.net/browse/JDK-8154757) as of Minecraft 1.11.2 Java ships with 8u25.

Users can press escape to free themselves from the message or to actually fix the issue install Java 8 and point their launcher to the newer `javaw.exe`. But really you should just host your resource packs elsewhere. Perhaps [Minepack](https://minepack.net/)?

You could also grant people the global [bypass permissions](Permissions#bypass-permissions).