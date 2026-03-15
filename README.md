# 🚀 Ansible 자동화 프로젝트

Rocky Linux 9 서버 자동화를 위한 Ansible 프로젝트입니다.

## 📁 프로젝트 구조

```
Ansible/
├── ansible.cfg              # Ansible 설정 파일
├── inventory/
│   ├── hosts.yml           # 인벤토리 (서버 목록)
│   └── group_vars/
│       ├── all.yml         # 전역 변수
│       └── rocky_servers.yml
├── playbooks/
│   ├── site.yml            # 메인 플레이북
│   ├── webserver.yml       # 웹서버 설정
│   ├── security.yml        # 보안 하드닝
│   └── update.yml          # 시스템 업데이트
├── roles/
│   ├── common/             # 공통 설정
│   ├── webserver/          # Nginx 웹서버
│   └── database/           # MariaDB
├── files/                   # 정적 파일
├── logs/                    # Ansible 로그
└── facts_cache/             # Facts 캐시
```

## 🛠️ 사전 준비

### 1. Ansible 설치 (macOS)
```bash
brew install ansible
```

### 2. SSH 키 설정
```bash
# SSH 키 생성 (없는 경우)
ssh-keygen -t ed25519 -C "ansible-key"

# Rocky Linux VM에 공개키 복사
ssh-copy-id root@192.168.241.128
```

### 3. 인벤토리 설정
`inventory/hosts.yml` 파일에서 서버 정보를 수정하세요:
```yaml
rocky-vm:
  ansible_host: 192.168.241.128
  ansible_user: root
  ansible_ssh_private_key_file: ~/.ssh/id_ed25519
```

## 🚦 빠른 시작

### 연결 테스트
```bash
ansible all -m ping
```

### 플레이북 실행
```bash
# 드라이런 (변경사항 미리 확인)
ansible-playbook playbooks/site.yml --check

# 실제 실행
ansible-playbook playbooks/site.yml

# 특정 태그만 실행
ansible-playbook playbooks/site.yml --tags "common"

# 특정 호스트만 실행
ansible-playbook playbooks/site.yml --limit "rocky-vm"
```

## 📚 플레이북 설명

| 플레이북 | 설명 |
|---------|------|
| `site.yml` | 모든 역할을 순차적으로 실행 |
| `webserver.yml` | Nginx 웹서버 설치 및 구성 |
| `security.yml` | SSH, 방화벽, fail2ban 보안 설정 |
| `update.yml` | 시스템 패키지 업데이트 |

## 🔧 역할(Roles) 설명

### common
- 필수 패키지 설치
- 타임존/로케일 설정
- 사용자 관리
- 방화벽 기본 설정

### webserver
- Nginx 설치 및 구성
- 가상 호스트 설정
- SSL 설정 (선택)
- SELinux 설정

### database
- MariaDB 설치 및 구성
- 데이터베이스/사용자 생성
- 보안 설정

## 🔐 Vault 사용 (민감 정보 암호화)

```bash
# Vault 파일 생성
ansible-vault create inventory/group_vars/vault.yml

# Vault 파일 편집
ansible-vault edit inventory/group_vars/vault.yml

# Vault 포함 플레이북 실행
ansible-playbook playbooks/site.yml --ask-vault-pass
```

## 📝 변수 우선순위

1. 명령줄 (`-e "var=value"`)
2. 플레이북 vars
3. 역할 vars/main.yml
4. group_vars/
5. 역할 defaults/main.yml

## 🐛 문제 해결

### 연결 실패 시
```bash
# SSH 연결 직접 테스트
ssh -i ~/.ssh/id_ed25519 root@192.168.241.128

# 상세 로그 확인
ansible all -m ping -vvv
```

### 권한 오류 시
```bash
# sudo 비밀번호 입력
ansible-playbook playbooks/site.yml --ask-become-pass
```

## 📖 참고 자료

- [Ansible 공식 문서](https://docs.ansible.com/)
- [Rocky Linux 문서](https://docs.rockylinux.org/)
- [Ansible Galaxy](https://galaxy.ansible.com/)

---

Made with ❤️ by Ansible
