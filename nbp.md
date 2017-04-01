 ./gradlew bootrun -PjvmArgs="-DPORT=9040"
 ./gradlew bootrun -PjvmArgs="-DPORT=9041"
 ./gradlew bootrun -PjvmArgs="-DPORT=9042"

java -Xmx128m  -Xmx256m -jar -DPORT=9042 nbp-service.jar 

  