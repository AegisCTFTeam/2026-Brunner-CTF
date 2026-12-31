- Solved by @Cooku222

하단 파이썬 스크립트를 powershell에 넣어서 서버에 접속하였고 프롬프트에 3번을 넣어 플래그를 획득할 수 있습니다.
```shell
PS C:\Users\sbjeo> @'
>> import ssl, socket
>>
>> host = "corporate-hotline-28d402117a009a7d-global.challs.brunnerne.xyz"
>> port = 1337
>>
>> ctx = ssl.create_default_context()
>> ctx.check_hostname = False
>> ctx.verify_mode = ssl.CERT_NONE
>>
>> sock = socket.create_connection((host, port))
>> ssock = ctx.wrap_socket(sock, server_hostname=host)
>>
>> while True:
>>     data = ssock.recv(4096)
>>     if not data:
>>         print("[연결 종료됨]")
>>         break
>>     print(data.decode(errors="replace"), end="")
>>     msg = input("> ")
>>     ssock.sendall((msg + "\n").encode())
>> '@ | Out-File -Encoding utf8 solve.py
PS C:\Users\sbjeo>
PS C:\Users\sbjeo> python solve.py
Welcome to the Brunnerne Inc. Corporate Hotline™

Press 1 to speak to Sales
Press 2 to contact the IT Helpdesk
Press 3 for important corporate information

> > 3
brunner{your_call_is_very_important_to_us}
```

- Flag: `brunner{your_call_is_very_important_to_us}`
