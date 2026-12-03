# Lab 08 — Docker networking

## Mục tiêu và trạng thái

Quan sát bridge, veth, embedded DNS, NAT và port publishing. Docker Engine và Lab 07 đã PASS ngày 2026-11-23; Lab 08 vẫn **NOT STARTED**. Lệnh SSH refresh ngày 2026-12-03 không tới được host từ execution environment này (DNS/network path lỗi trước khi chạy remote command); người dùng xác nhận SSH hoạt động từ máy của họ. Runtime hiện tại vì vậy chưa được refresh. Không có Lab 08 object nào được tạo.

## Lý thuyết

- Default bridge tạo L2 segment ảo trên host; mỗi container có network namespace và veth pair nối vào bridge.
- User-defined bridge cung cấp DNS discovery theo container/service name. Container outbound thường dùng masquerade/SNAT; port publishing cài host-to-container forwarding/DNAT.
- `127.0.0.1:HOST:CONTAINER` giới hạn listener ở loopback; `HOST:CONTAINER` có thể bind trên mọi host interface. Docker quản lý packet filtering rules và có thể bypass cách UFW xử lý traffic INPUT thông thường.
- Docker network không mã hóa traffic trong bridge và không thay thế authentication giữa services.

## Kiến trúc

```text
127.0.0.1:8080 -> host netfilter/NAT -> docker bridge -> container:8080
                                           | veth
                                      network namespace
```

## Preflight chỉ đọc

Đọc [Lab 07](../07-docker-engine/README.md), skill container runtime, [resource budget](../../docs/resource-budget.md) và firewall runbook. Trước khi thay đổi, refresh `host-change`, key-only SSH, hai management sessions độc lập, rescue-console access và resource gates. Ghi baseline Docker networks/containers, listeners và Docker-managed firewall summaries vào local-only evidence; không commit raw addresses/rules.

```bash
docker network ls
docker network inspect bridge
docker ps --format '{{.Names}} {{.Ports}}'
docker compose -f applications/dotnet-sample-api/compose.yaml config
ss -lnt
```

## Change set cần phê duyệt trước khi chạy

`docker compose up` không chỉ khởi chạy process: Compose tạo user-defined bridge/default network, veth endpoints và Docker-managed packet-filter/NAT state. Port publish vẫn làm thay đổi host network path dù chỉ bind `127.0.0.1`. Cần approval riêng cho đúng change set bên dưới; cài Docker trước đây không tự cấp quyền cho Lab 08. `public-services` không cần nếu binding và kiểm tra chỉ ở loopback.

- Project: `devops-lab-lab08`.
- Compose: [sample API](../../applications/dotnet-sample-api/compose.yaml), bind `127.0.0.1:8080:8080`, không volume, không restart.
- Container limits: 192 MiB RAM, 0.50 CPU, 64 PIDs; read-only root, drop all capabilities, `no-new-privileges`.
- Thời lượng tối đa: 10 phút; trước khi `up`, arm và verify một systemd cleanup timer chỉ chạy `docker compose ... down --remove-orphans` cho project này.
- Không đổi SSH/UFW/provider firewall/routing, không mở public ports, không xóa volumes hoặc Docker data khác.
- `scripts/run-remote.ps1` hiện mới upload shell scripts, chưa upload API build context. Cần bổ sung đường staging tạm có kiểm tra và cleanup chính xác trước khi có thể chạy Compose trên VPS.

Sau approval, xác nhận không có port conflict rồi chạy bằng đúng Compose project name. Compose `build` chạy trên host Docker và phần build không bị giới hạn bởi `mem_limit` của container; nếu resource gate không đủ headroom thì dừng và dùng GitHub-hosted build evidence thay vì build trên VPS.

```bash
docker compose -p devops-lab-lab08 -f applications/dotnet-sample-api/compose.yaml up --build --detach
container_id="$(docker compose -p devops-lab-lab08 -f applications/dotnet-sample-api/compose.yaml ps -q sample-api)"
test -n "$container_id"
docker inspect --format '{{json .NetworkSettings.Networks}}' "$container_id"
docker port "$container_id"
sudo ss -lnt
curl --fail --silent --show-error http://127.0.0.1:8080/health/live
curl --fail --silent --show-error http://127.0.0.1:8080/health/ready
```

Các lệnh trên là kế hoạch, chưa thực thi. Khi được duyệt, dùng cùng `-p devops-lab-lab08` cho toàn bộ `compose ps`, `inspect` và cleanup. Xác minh host binding bằng `docker compose ps`, `docker port`, `docker inspect` và `ss`; sau đó smoke test qua SSH tunnel. Không thử Internet/public access.

## Hands-on và expected output

1. Ghi network driver, subnet/gateway đã cấp runtime-local; không công bố host routes/IPs.
2. Xác minh app container và gateway cùng network namespace policy như khai báo.
3. Xác minh `docker port` chỉ trả loopback binding.
4. Tạo SSH tunnel `ssh -N -L 8080:127.0.0.1:8080 devops-lab` trong terminal riêng, gọi smoke test từ local, rồi đóng tunnel.
5. So sánh app reachability local loopback với không có public listener.

Actual runtime result: **NOT TESTED**; chưa có network/container nào được tạo. Docker image build trên VPS cũng chưa được thử; Compose runtime limits không giới hạn bộ nhớ/CPU dùng trong giai đoạn build.

## Troubleshooting

- DNS service name không resolve: so sánh `docker network inspect` và container attachments; không dùng container IP cố định.
- Local API không phản hồi: xác minh container health/logs, host port binding, listener và tunnel destination.
- Port bind bị từ chối: host port có thể đang dùng; chọn port local khác, vẫn giới hạn `127.0.0.1`.
- Firewall behavior không như mong đợi: dừng lab service, quan sát ruleset; không sửa UFW/nftables để né lỗi.

## Security, rollback, cleanup

- Không `--network host`; không publish IPv4/IPv6 public port; không mở provider port.
- Trước khi `up`, lưu baseline sanitized và arm cleanup timer cho đúng project. Docker bridge/packet-filter effects là host network state; không coi `compose down` là rollback toàn bộ firewall/sysctl state.
- Cleanup bằng `docker compose -p devops-lab-lab08 -f applications/dotnet-sample-api/compose.yaml down --remove-orphans` đúng project. Không dùng `down -v`; lab này không cần volume.
- Xác minh không còn app container, network mới, listener hoặc SSH tunnel process.
- Chỉ dừng cleanup timer sau khi container/network/listener đã biến mất, SSH mới vẫn hoạt động và Docker-managed network state đã được xem lại. Không restore raw host firewall snapshots.

## Interview Q&A

1. **Bridge và host network khác gì?** Bridge dùng network namespace/veth; host mode chia sẻ network stack host và giảm cách ly.
2. **Port publishing làm gì?** Tạo forwarding/NAT mapping từ host address/port đến container port.
3. **Tại sao localhost binding quan trọng?** Nó tránh tạo listener trên các interface public; vẫn phải xác minh runtime mapping và provider policy.
4. **Docker DNS hoạt động ở đâu?** User-defined Docker networks cung cấp DNS theo service/container identity trong phạm vi network.
5. **Network isolation có thay auth không?** Không; network membership chỉ giảm reachability, không xác thực caller.

## Verification và cleanup record

- VPS Docker networking: **NOT STARTED — fresh preflight and scoped network-change approval pending**.
- Cleanup: **NOT APPLICABLE**, chưa tạo object nào; không có remote command chạy ngày 2026-12-03.
- Official reference: [Docker networking](https://docs.docker.com/engine/network/), [packet filtering/firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/).
