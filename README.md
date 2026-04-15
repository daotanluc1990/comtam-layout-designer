# 🍚 Cơm Tấm Layout Designer

> Tự động thiết kế sơ đồ mặt bằng 2D cho chuỗi cơm tấm  
> 4 pattern · Scoring 0–100 · Phân tích vận hành · Export PNG/PDF

---

## ⚡ Deploy lên Vercel (3 bước)

### Bước 1 — Push lên GitHub
```bash
git init
git add .
git commit -m "init: comtam layout designer"
gh repo create comtam-layout --public --push
```

### Bước 2 — Deploy lên Vercel
```bash
npm i -g vercel
vercel
# Chọn: Next.js
# Framework: Next.js (auto-detect)
# Build: next build
# Output: .next
```

### Bước 3 — Xong
```
✓ Production URL: https://comtam-layout.vercel.app
```

---

## 🛠 Chạy local

```bash
npm install
npm run dev
# → http://localhost:3000
```

---

## 🏗 Kiến trúc hệ thống

```
src/
├── lib/
│   ├── types.ts        ← Tất cả TypeScript types
│   ├── engine.ts       ← Layout generator (4 patterns)
│   ├── scoring.ts      ← Rule-based scorer (0–100)
│   └── analysis.ts     ← Text analysis generator
├── components/
│   ├── LayoutCanvas.tsx ← SVG renderer + Export
│   ├── LayoutForm.tsx   ← Input form
│   ├── AnalysisPanel.tsx ← Score + Analysis display
│   ├── ScoreCard.tsx    ← Gallery card
│   └── ZoneLegend.tsx   ← Color legend
└── app/
    ├── page.tsx         ← Main page
    ├── layout.tsx       ← Root layout
    └── globals.css      ← Styles + Print styles
```

---

## 📐 Hệ thống tọa độ

```
(0,0) = góc trên-trái trong nhà (mặt tiền)
y < 0 = vỉa hè (phía đường)
y > 0 = bên trong nhà

svgX(mx) = (mx + MARGIN) * scale
svgY(my) = (my + sidewalkDepth + MARGIN) * scale

scale = 680px / (interiorWidth + 2*MARGIN)
```

---

## 🔧 Thêm pattern mới (không cần dev chuyên sâu)

### 1. Khai báo type
Trong `src/lib/types.ts`:
```typescript
export type PatternId = 
  | "left-right" | "front-back" | "online-first" | "corner"
  | "L-shape";   // ← thêm vào đây
```

### 2. Viết generator
Trong `src/lib/engine.ts` — thêm hàm mới:
```typescript
function generateLShape(input: LayoutInput): Omit<GeneratedLayout, "score" | "analysis"> {
  const { interiorWidth: W, interiorDepth: D, onlineRatio: R } = input;
  
  // Định nghĩa zones (x, y, width, height trong mét)
  const zones: Zone[] = [
    { id: "pickup", type: "PICKUP", label: "Giao hàng",
      x: 0, y: 0, width: 2, height: 2, fillColor: "#4ADE80" },
    // ... thêm các zone khác
  ];
  
  // Định nghĩa thiết bị, bàn, luồng...
  
  return {
    id: `lshape-${Date.now()}`,
    patternId: "L-shape",
    patternName: "Hình L",
    patternEmoji: "⌐",
    patternDescription: "Mặt bằng hình L — bếp vuông góc",
    input, zones, equipment: [], tables: [], doors: [], flowArrows: [],
  };
}
```

### 3. Đăng ký trong generators map
```typescript
const generators = {
  "left-right":   generateLeftRight,
  "front-back":   generateFrontBack,
  "online-first": generateOnlineFirst,
  "corner":       generateCorner,
  "L-shape":      generateLShape,  // ← thêm vào đây
};
```

### 4. Thêm vào PATTERN_OPTIONS trong LayoutForm
```typescript
{ id: "L-shape", emoji: "⌐", name: "Hình L", desc: "Bếp vuông góc" }
```

**Xong!** Không cần sửa gì thêm — scoring và analysis tự chạy.

---

## 📊 Rule Engine — Scoring

| Tiêu chí     | Max | Mô tả                              |
|-------------|-----|------------------------------------|
| Flow        | 30  | Luồng vận hành không giao cắt      |
| Capacity    | 25  | Số bàn + công suất đóng gói        |
| Separation  | 20  | Tách 3 luồng: khách/nhân viên/shipper |
| Operations  | 15  | Bếp 1 chiều, WC OK, lối đi ≥ 0.9m |
| Scalability | 10  | Nhân bản chuỗi                     |

**Điểm mẫu (70% online):**
- Trái–Phải: 94/100
- Online-First: 91/100
- Góc Phố: 83/100
- Trước–Sau: 77/100

Sửa điểm: `src/lib/scoring.ts` — `FLOW_BASE`, `SEP_BASE`, etc.

---

## 🖨 Export bản vẽ

| Cách             | Nút                | Kết quả             |
|------------------|--------------------|---------------------|
| SVG vector       | ↓ SVG              | File .svg           |
| PNG ảnh (2x)     | ↓ PNG              | File .png retina    |
| PDF (qua Print)  | 🖨 In / PDF        | PDF qua trình duyệt |

---

## 🚀 Nâng cấp tiếp theo

### Phase 2: Lưu & Chia sẻ
- Supabase DB để lưu layouts theo user/store
- URL sharing: `/layout/[id]`

### Phase 3: Multi-store
- Dashboard tổng hợp tất cả cửa hàng
- So sánh layout giữa các chi nhánh
- Template library

### Phase 4: AI-powered
- Gọi Claude API từ artifacts để gợi ý layout tối ưu
- Tích hợp dữ liệu doanh thu thực tế → auto-optimize

### Phase 5: Export chuyên nghiệp
- CAD-grade export (.dxf) cho đội thi công
- Material list tự động (diện tích sàn, số lượng thiết bị)

---

## 🔑 Thiết bị chuẩn theo layout

```
Sơ chế:   3 bàn sơ chế (1.2m × 0.6m)
           1 bồn rửa (0.6m × 0.5m)
           1 tủ mát đứng (0.6m × 0.6m)
           1 tủ đông 2 ngăn (0.7m × 0.6m)

Nấu:      Bếp nướng (chiều dài zone × 0.55m)
           Bếp chiên (zone × 0.5)
           1 tủ hấp cơm 12 ngăn (0.65m × 0.6m)

Đóng gói: 3 bàn đóng gói (1.2m × 0.6m mỗi bàn)
           1 kệ bao bì 1.2m × 0.4m

Thu ngân:  1 bàn thu ngân (1.2m × 0.6m)
           2 tủ kính (0.65m × 0.5m mỗi cái)
```

---

Built with Next.js 14 · TailwindCSS · Custom SVG Engine · No external chart libs
