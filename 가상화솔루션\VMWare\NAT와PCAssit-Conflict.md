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
  2차 확인
  * vmware의 설정을 변경하고 다시 reload를 해야만 설정파일이 적용이 됩니다.
  * vmnet1의 3번째 자리수만 변경하고 reload시 정상적으로 접속이 되었습니다.
   vmnet1 192.168.29.0 → 192.168.30.0 (vmnet8는 초기값[default] 대로 192.168.194.0 으로 복원함.)
참고 
  - https://communities.vmware.com/t5/VMware-Fusion-Discussions/Fusion-8-5-10-hijacks-route-to-192-168-2-x/td-p/2285058

  - vment1,vment8의 용도가 무엇인가?
    vmnet1 – Host Only Network 라고 부르며, 게스트컴퓨터와 호스트컴퓨터만이 서로 네트워킹이 된다고 생각하면 됩니다. 
    그래서 외부네트워크로 연결되지 않습니다
      예)로 NIC가 물리적으로 1개가 존재하면 vmnet1만 만들어지며 2개 이상이면 vmnet1,vmnet2...식으로 증가 된다.
    VMNet8 – NAT 라고 부르며 Vmware 가 가상의 게이트웨이 역할을 해주어서 이 가상의 게이트웨이를 통해서 
    외부 네트워크와 연결이 되는 것입니다.

    Vmware가 가상의 게이트웨이, DHCP서버, DNS 서버 역할을 모두 해주는 것입니다.. 그러므로, 
    VMNet8 (NAT)로 네트워크를 설정하게 되면
    그 내부의 게스트컴퓨터는 모두 가상의 DHCP서버에게 IP주소를 할당 받을 수 있게 되는 것입니다.
    또, 가상의 게이트웨이를 통해서 외부로 접속도 하고요..


```