# mesi và việc tách project - **không phải làm gì**

Trạng thái: **đã đúng chuẩn sẵn** (kiểm tra 2026-09-02)

---

## 1. Kết luận ngắn

mesi đã nằm ở project riêng `kyphan38-mesi-app`, database `(default)`. Đó chính
là hình dạng mà cogi, logi, noda đang phải bò tới. **Không có bước migrate nào.**

Tài liệu này tồn tại vì hai lý do:
1. Ghi lại lý do vì sao mesi được đặt tên như vậy, để lần sau khỏi thắc mắc.
2. Ghi vài việc dọn nhỏ, làm cũng được không làm cũng được.

---

## 2. Quy ước tên - mesi là cái quyết định format

Bốn app dùng chung một format:

```
kyphan38-<app>-app
```

| App | Project ID | Database |
| --- | --- | --- |
| cogi | `kyphan38-cogi-app` | `(default)` |
| logi | `kyphan38-logi-app` | `(default)` |
| noda | `kyphan38-noda-app` | `(default)` |
| mesi | `kyphan38-mesi-app` | `(default)` |

Vì sao có hậu tố `-app` hơi thừa? Vì `kyphan38-mesi-app` **đã tồn tại rồi**, và
project ID của Firebase **không đổi tên được** (chỉ đổi được display name).

Có hai lựa chọn:
- Format `kyphan38-<app>` → đẹp hơn, nhưng phải migrate mesi một cách vô ích:
  tạo project mới, đăng nhập lại, đổi UID, chép lại dữ liệu. Tốn công, có rủi ro,
  đổi lại được đúng mấy ký tự trong tên.
- Format `kyphan38-<app>-app` → mesi khớp luôn, **tiết kiệm hẳn một lần migrate**.

Chọn cái thứ hai. Tên hơi thừa một chút, nhưng nhất quán và không tốn gì.

---

## 3. Hiện trạng mesi (đã kiểm tra)

| Mục | Giá trị |
| --- | --- |
| Project | `kyphan38-mesi-app` - **riêng, không chung với ai** |
| Database | `(default)` - `firebase-client.ts:59,68` không truyền database id |
| Dữ liệu | `users/{uid}/{profile,meals,ingredients}/{docId}` |
| Auth | Google popup, allowlist ở 3 lớp (client / API route / edge middleware) |
| Storage | **không dùng** (có biến env bucket nhưng không gọi SDK bao giờ) |
| Cloud Functions | **không có** |
| FCM | không dùng |
| Indexes | 4 composite trên `meals` |
| Rules | `users/{uid}/{collectionName}/{docId}` với `collectionName in ["profile","meals","ingredients"]` |

`firebase.json` đã ở dạng object đúng chuẩn:

```json
{
  "firestore": {
    "rules": "firestore.rules",
    "indexes": "firestore.indexes.json"
  }
}
```

Không có gì phải sửa.

---

## 4. Việc dọn nhỏ (tuỳ chọn, không gấp)

Không cái nào liên quan tới migrate. Chỉ là chỗ chưa gọn.

- [ ] **Thiếu `.firebaserc`.** Repo không có file này, nên mỗi lần deploy phải
      `firebase use --add` hoặc `--project`. Thêm vào cho chắc:
      ```json
      { "projects": { "default": "kyphan38-mesi-app" } }
      ```
- [ ] **Không có script `typecheck`.** Hiện phải gõ tay `npx tsc --noEmit`.
      Thêm vào `package.json`:
      ```json
      "typecheck": "tsc --noEmit"
      ```
- [ ] **Không có test nào.** Không có file `*.test.*`, không có test runner.
      Chưa cần làm ngay, nhưng nên biết: mọi thay đổi ở mesi hiện chỉ được chặn
      bởi `next build` (nó có bắt lỗi TypeScript).
- [ ] **`NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` chưa dùng đến.** Cứ để đó cũng
      được - mai này dùng Storage thì có sẵn.

---

## 5. Khi nào mesi cần đọc lại tài liệu này

Chỉ khi bạn định **gộp** mesi vào project khác. Đừng làm. Lý do đã ghi rõ trong
`logi/roadmap/PLAN-project-split.md` mục 1: chung project là chung Auth user pool,
chung không gian tên function, chung `storage.rules`, chung quota. Ba app kia
đang mất công tách ra khỏi đúng cái đống đó.

mesi đang ở đúng chỗ. Để yên.
