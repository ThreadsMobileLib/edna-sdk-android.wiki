Для работы чата в режиме SSL pinning нужно провести некоторые манипуляции.

1. В папку res/raw поместить публичный сертификат. 
 
2. В классе Application в месте инициализации ConfigBuilder, добавить список сертификатов. Например: 

```	.certificateRawResIds(Collections.singletonList(R.raw.crt));	```

3. В манифесте прописать сетевой конфиг. Например:

```	android:networkSecurityConfig="@xml/network_security_config"	``` 

	В содержимом конфигурационного файла нужно указать или добавить сетевой профиль. Например:
```
	<network-security-config> 
	    <domain-config cleartextTrafficPermitted="false"> 
        	<domain includeSubdomains="true">your_domain/</domain> 
	        <trust-anchors> 
        	    <certificates src="@raw/crt"/> 
	        </trust-anchors> 
	    </domain-config> 
	</network-security-config>```