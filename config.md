spring.cloud.config.failFast=true
spring.cloud.config.retry.initial-interval=1000
spring.cloud.config.retry.max-interval=10000
spring.cloud.config.retry.max-attempts=50
spring.cloud.config.retry.multiplier=1.5

	compile('org.springframework.boot:spring-boot-starter-aop')
	compile group: 'org.springframework.retry', name: 'spring-retry', version: '1.2.0.RELEASE'