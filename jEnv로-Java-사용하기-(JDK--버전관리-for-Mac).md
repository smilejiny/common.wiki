## jEnv란?
> JDK버전 관리 도구이다. 여러개의 jdk설치해두고 손쉽게 버전을 변경해가며 사용할수 있게 한다.
> mac 환경에서 jEnv를 설치하고 사용하는 방법을 정리한다.

## jEnv설치및 설정하기
Mac os기준으로 brew를 이용하면 바로 설치 가능하다 

```bash
$ brew install jenv
```

설치 되어있는 모든 버전의 자바를 확인하려면 /usr/libexec/java_home -V 을 입력해서 확인 가능하다.
```bash
$ /usr/libexec/java_home -V
Matching Java Virtual Machines (6):
    15.0.1 (x86_64) "Oracle Corporation" - "OpenJDK 15.0.1" Library/Java/JavaVirtualMachines/openjdk-15.0.1/Contents/Home
    15.0.1 (x86_64) "Oracle Corporation" - "Java SE 15.0.1" /Library/Java/JavaVirtualMachines/jdk-15.0.1.jdk/Contents/Home
    1.8.271.09 (x86_64) "Oracle Corporation" - "Java" /Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home
    1.8.0_275 (x86_64) "Amazon" - "Amazon Corretto 8" Library/Java/JavaVirtualMachines/corretto-1.8.0_275/Contents/Home
    1.8.0_275 (x86_64) "AdoptOpenJDK" - "AdoptOpenJDK 8" /Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home
    1.8.0_275 (x86_64) "UNDEFINED" - "Zulu 8.50.0.51" /Library/Java/JavaVirtualMachines/zulu-8.jdk/Contents/Home
```
각자의 환경에 맞게 설치한 jdk 확인가능하다.

만약 안나온다면 openjdk로 검색해서 brew install adoptopenjdk 하면 다운받을수있다. 최신 버전으로 다운될것이다.
```bash
$brew install adoptopenjdk
```

jEnv초기화 하기
```bash
$ echo 'export PATH="HOME/.jenv/bin:$PATH"'>> ~/.bash_profile
$ echo 'eval "$(jenv init -)"' >> ~/.bash_profile
```
변경된 설정을 반영하기 위해 source 명령어 입력 source ~/.bash_profile

```bash
$ source ~/.bash_profile
jenv has been updated, process to refresh plugin links
```

jEnv사용하기
jEnv에 사용할 자바버전들을 추가할예정 jenv add명령어를 사용하여 사용
```bash
$ jenv add /Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home

openjdk64-1.8.0.275 added
1.8.0.275 added
1.8 added
```
```bash
$ jenv versions
* system (set by /Users/.jenv/version)
  1.8
  1.8.0.275
  openjdk64-1.8.0.275

```

jenv설정까지 완료~

