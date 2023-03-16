### 이슈 : VMWare 구동시 PCAssist 네트워크 연결을 즉시 중단 시킴
```
원인 및 이유
  PCAssist의 서비스 주소 : 사설IP인 192.168.29.107, 192.168.29.108 사용
  VMWare의 default Subnet : 192.168.2.0
  동일한 IP(subnet)을 사용하기때문에 VMWare에서 PCassist가 우선실행되어도 강제로 network를 차단 시킴
해결방안
  설정파일을 가지고 있는 VWWare의 "/Library/Preferences/VMWare Fusion/networking" 파일의 구성을 변경 한다.
  192.168.2.0 → 192.168.3.0 ~ 192.168.255.0
  * pcassist에서는 3번째 자리가 동일하지 않아서 2번째 자리의 숫자를 변경했음.
참고 
  https://communities.vmware.com/t5/VMware-Fusion-Discussions/Fusion-8-5-10-hijacks-route-to-192-168-2-x/td-p/2285058

```