# awsx — AWS SSO Account Switcher

> Project 0. Mục tiêu: Ship trong 2 tuần. Tool đầu tiên bằng Go. Dùng thật hàng ngày.

---

## 0. Triết lý học — Claude là thầy, không phải người làm thuê

**Claude trong project này đóng vai:**
- 👨‍🏫 **Người thầy** — giải thích WHY trước khi HOW
- 🤝 **Coding companion** — pair programming, không làm thay
- 🧭 **Support coach** — hỏi để cậu tự nghĩ ra, không spoil đáp án ngay

**Nguyên tắc làm việc:**

> Claude KHÔNG viết code để cậu copy-paste. Claude hướng dẫn để cậu tự viết.

Khi cậu hỏi "viết giúp tớ function X":
- Claude sẽ hỏi ngược: "Cậu nghĩ function đó cần làm gì? Input/output là gì?"
- Sau đó gợi ý approach, cậu tự code
- Claude review + chỉ chỗ cần cải thiện

Khi cậu bị stuck:
- Claude cho hint từng bước nhỏ, không dump cả solution
- Nếu stuck quá 15 phút → Claude mới show partial code + giải thích

**Lộ trình lên đỉnh Gopher — 4 tầng:**

```
Tầng 1 — Survival (Week 1-2, project này)
  Viết được CLI tool chạy được. Hiểu struct, interface, error handling.

Tầng 2 — Fluency (tháng 2-3)
  Đọc Go code người khác hiểu ngay. Biết khi nào dùng goroutine, channel.

Tầng 3 — Idiomatic (tháng 4-6)
  Code Go "đúng mùi" — không viết Go như Python/JS. Biết Go proverbs.

Tầng 4 — Production (tháng 6+)
  Profile, benchmark, memory management. Ship tool người khác dùng thật.
```

**Cách hỏi Claude hiệu quả nhất:**

| Thay vì... | Hỏi thế này... |
|-----------|----------------|
| "Viết giúp tớ function login" | "Tớ đang nghĩ flow login như này: [...]. Approach này có vấn đề gì ko?" |
| "Code bị lỗi, fix giúp" | "Lỗi này là: [...]. Tớ đoán nguyên nhân là [...]. Đúng không?" |
| "Cách dùng AWS SDK?" | "Tớ đọc docs thấy cần dùng X, nhưng không hiểu tại sao cần Y. Giải thích được không?" |

**Rule vàng:** Cậu gõ mọi dòng code. Claude chỉ là GPS — chỉ đường, cậu lái xe.

---

## 1. Setup trước khi code (1 lần)

### GitHub repo
- [ ] Tạo repo: `github.com/duydoxuan/awsx`
- [ ] Visibility: **Public**
- [ ] License: MIT
- [ ] Add `.gitignore` cho Go: https://github.com/github/gitignore/blob/main/Go.gitignore
- [ ] Clone về WSL: `git clone git@github.com:[username]/awsx.git && cd awsx`

### Go project init
```bash
go mod init github.com/duydoxuan/awsx
```

### Project structure (tạo folders)
```
awsx/
├── cmd/                  # Cobra commands
│   ├── root.go           # Root command + global flags
│   ├── ls.go             # awsx ls — list accounts
│   ├── use.go            # awsx use <account> — switch
│   ├── login.go          # awsx login — SSO login
│   └── whoami.go         # awsx whoami — current session
├── internal/
│   ├── sso/              # AWS SSO/Identity Center client
│   │   ├── client.go     # SSO API wrapper
│   │   └── cache.go      # Token/credential caching
│   ├── config/
│   │   └── config.go     # Config file loading (~/.awsx/config.yaml)
│   └── output/
│       └── printer.go    # Table/colored output formatting
├── main.go               # Entry point — calls cmd.Execute()
├── go.mod
├── go.sum
├── Makefile
├── README.md
└── .goreleaser.yml       # Optional: auto-build releases
```

### Dependencies cài đặt
```bash
# CLI framework
go get github.com/spf13/cobra@latest

# AWS SDK v2
go get github.com/aws/aws-sdk-go-v2
go get github.com/aws/aws-sdk-go-v2/config
go get github.com/aws/aws-sdk-go-v2/service/sso
go get github.com/aws/aws-sdk-go-v2/service/ssooidc
go get github.com/aws/aws-sdk-go-v2/service/sts

# Credential caching (OS keyring)
go get github.com/zalando/go-keyring

# Pretty output
go get github.com/fatih/color
go get github.com/olekukonez/tablewriter

# Config file
go get gopkg.in/yaml.v3
```

---

## 2. Features — ship theo thứ tự

### Week 1: Core (phải ship)

**Feature 1: `awsx login`**
- [ ] Open browser → AWS SSO login page
- [ ] Nhận OIDC token từ IAM Identity Center
- [ ] Cache token vào `~/.awsx/token.json` (hoặc keyring)
- [ ] Print: `✓ SSO login successful (token cached, expires in Xh)`

**Feature 2: `awsx ls`**
- [ ] Dùng SSO token → call `ListAccounts` + `ListAccountRoles`
- [ ] Print bảng đẹp:
  ```
  #   ACCOUNT NAME        ACCOUNT ID      ROLE
  1   prod-main           123456789012    AdministratorAccess
  2   prod-ecommerce      234567890123    PowerUserAccess
  3   staging             345678901234    AdministratorAccess
  ...
  ```
- [ ] Cache danh sách accounts (tránh call API mỗi lần)

**Feature 3: `awsx use <account>`**
- [ ] Accept tên account HOẶC số thứ tự từ `awsx ls`
- [ ] Call `GetRoleCredentials` → lấy temporary credentials
- [ ] Export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`
- [ ] Hoặc write vào `~/.aws/credentials` dưới profile `[awsx]`
- [ ] Print: `✓ Switched to prod-main (AdministratorAccess) — expires in 8h`

**Feature 4: `awsx whoami`**
- [ ] Call STS `GetCallerIdentity`
- [ ] Print current account, role, expiry time

### Week 2: Polish + Ship

**Feature 5: Config file**
- [ ] `~/.awsx/config.yaml` — lưu SSO start URL, region, default account
  ```yaml
  sso_start_url: https://your-org.awsapps.com/start
  sso_region: ap-southeast-1
  default_account: prod-main
  ```
- [ ] `awsx init` command tạo config lần đầu (interactive prompts)

**Feature 6: Fuzzy matching**
- [ ] `awsx use prod` → match `prod-main` nếu unique
- [ ] Nếu multiple match → hiện list để chọn

**Feature 7: Shell integration**
- [ ] `eval $(awsx use prod-main --export)` → export env vars cho current shell
- [ ] Hoặc: `awsx use prod-main --profile awsx` → write to AWS credentials file

**Feature 8: README xịn**
- [ ] Badges (Go version, license, release)
- [ ] Demo GIF/screenshot
- [ ] Install instructions (go install + binary download)
- [ ] Usage examples
- [ ] Config reference

---

## 3. Config cho AWS IAM Identity Center

Cậu cần những thông tin này từ Snaptec AWS:

```yaml
# Lấy từ AWS Console → IAM Identity Center → Settings
sso_start_url: [FILL: https://your-org.awsapps.com/start]
sso_region: [FILL: ap-southeast-1 hoặc region khác]
```

Test thử bằng AWS CLI trước:
```bash
aws configure sso
# Follow prompts → nó sẽ hỏi start URL + region
# Sau khi login xong, check: aws sso list-accounts
```

Nếu `aws sso list-accounts` trả ra 15 accounts → cậu có đủ permissions để build awsx.

---

## 4. Makefile

```makefile
APP_NAME := awsx
VERSION := $(shell git describe --tags --always --dirty 2>/dev/null || echo "dev")

.PHONY: build run test clean install

build:
    go build -ldflags "-X main.version=$(VERSION)" -o bin/$(APP_NAME) .

run: build
    ./bin/$(APP_NAME)

test:
    go test ./... -v

clean:
    rm -rf bin/

install: build
    cp bin/$(APP_NAME) $(GOPATH)/bin/$(APP_NAME)

lint:
    golangci-lint run ./...
```

---

## 5. Testing strategy

**Unit tests (Week 1):**
- [ ] `internal/sso/client_test.go` — mock AWS API responses, test account parsing
- [ ] `internal/config/config_test.go` — test config file loading, defaults
- [ ] Table-driven tests cho account matching logic

**Integration test (Week 2, optional):**
- [ ] `awsx ls` chạy với real SSO credentials → verify output format
- [ ] Chỉ chạy manual, không trong CI (cần real AWS creds)

---

## 6. Git workflow

```bash
# Branch strategy đơn giản
main        ← always deployable
feat/login  ← feature branch per feature
feat/ls
feat/use
feat/whoami
```

**Commit convention:**
```
feat: add awsx login command
feat: add awsx ls with table output
fix: handle expired SSO token gracefully
docs: add README with usage examples
test: add table-driven tests for account matching
```

**Daily routine:**
1. `git checkout -b feat/xxx`
2. Code + test
3. `git add . && git commit -m "feat: xxx"`
4. `git push origin feat/xxx`
5. Merge to main khi feature done (hoặc PR nếu muốn practice)

---

## 7. Milestone checklist

### Day 1-2: Scaffold
- [ ] `go mod init`, Cobra root command, `main.go` prints "awsx v0.1"
- [ ] `make build` chạy được
- [ ] First git push

### Day 3-4: Login + List
- [ ] `awsx login` opens browser, caches token
- [ ] `awsx ls` prints account list from SSO

### Day 5-7: Use + Whoami
- [ ] `awsx use <account>` switches credentials
- [ ] `awsx whoami` prints current identity
- [ ] **Tự dùng thử tại Snaptec → verify it works**

### Day 8-10: Polish
- [ ] Config file support
- [ ] Fuzzy matching
- [ ] Error messages friendly (token expired, no config, etc.)
- [ ] Unit tests

### Day 11-14: Ship
- [ ] README with screenshots/GIF
- [ ] `go install` works
- [ ] Share với Snaptec team
- [ ] First GitHub tag: `v0.1.0`
- [ ] **Celebrate — cậu vừa ship tool đầu tiên bằng Go** 🎉

---

## 8. Học gì qua project này

Sau 2 tuần, cậu sẽ biết (không phải "đọc qua" mà "đã dùng"):

| Go concept | Dùng ở đâu trong awsx |
|------------|----------------------|
| Structs & methods | Account, Credential, Config types |
| Interfaces | SSO client interface (mock cho test) |
| Error handling | AWS API errors, file not found, token expired |
| Packages & imports | cmd/, internal/sso/, internal/config/ |
| Testing (table-driven) | Account matching, config parsing |
| CLI framework (Cobra) | Commands, flags, args |
| AWS SDK Go v2 | SSO, SSOOIDC, STS services |
| File I/O | Config YAML, token cache |
| OS/env manipulation | Export env vars, exec shell |
| JSON/YAML marshal | Token cache, config file |

Đây là **80% Go fundamentals** cậu cần cho Cost Reporter. Project 0 là bootcamp nén 2 tuần.

---

## 9. Existing tools tham khảo (đừng copy, học patterns)

- **granted** (github.com/common-fate/granted) — Go CLI switch AWS profiles, rất popular. Xem cách họ handle credential export.
- **aws-sso-cli** (github.com/synfinatic/aws-sso-cli) — full-featured SSO CLI. Xem architecture.
- **awsume** (Python) — cậu có thể đang dùng. Build Go version tốt hơn.

**Differentiator của awsx so với granted:**
- Focused chỉ SSO Identity Center (granted support nhiều thứ → complex)
- Snaptec-tuned defaults (15 accounts, cậu biết pain points)
- Minimal — 1 binary, no dependencies

---

## 10. Bắt đầu NGAY

```bash
# SSH vào WSL
ssh dev-wsl

# Tạo project
mkdir -p ~/awsx && cd ~/awsx
go mod init github.com/duydoxuan/awsx

# Cài Cobra
go get github.com/spf13/cobra@latest

# Tạo main.go
cat > main.go << 'EOF'
package main

import "github.com/[username]/awsx/cmd"

func main() {
    cmd.Execute()
}
EOF

# Tạo cmd/root.go
mkdir -p cmd
cat > cmd/root.go << 'EOF'
package cmd

import (
    "fmt"
    "os"
    "github.com/spf13/cobra"
)

var rootCmd = &cobra.Command{
    Use:   "awsx",
    Short: "Fast AWS SSO account switcher",
    Long:  "awsx lets you switch between AWS SSO accounts in seconds.",
}

func Execute() {
    if err := rootCmd.Execute(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
EOF

# Build + run
go mod tidy
go build -o bin/awsx .
./bin/awsx --help

# Nếu thấy "awsx lets you switch..." → DONE. First Go binary shipped.
# Git init + push
git init
git add .
git commit -m "feat: initial scaffold with Cobra root command"
git remote add origin git@github.com:[username]/awsx.git
git push -u origin main
```

**Thay `[username]` bằng GitHub username thật của cậu.**

Khi thấy `awsx lets you switch between AWS SSO accounts in seconds.` trên terminal → cậu đã bắt đầu rồi.

Quay lại đây hoặc hỏi Claude Code khi stuck. Lesgo. 🚀
