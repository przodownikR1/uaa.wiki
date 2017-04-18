keytool -genkeypair -alias mykey -keyalg RSA -dname "CN=UUA,OU=Unit,O=scalatech,L=Warsaw,S=Mazowieckie,C=PL" \
  -keypass secret -keystore server.jks -storepass slawek \
  -validity 365