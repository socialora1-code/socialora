# Socialora Micro-Tool Şablonu (`TOOL_TEMPLATE.md`)

Codex Cloud üzerinde `getsocialora.com` için yeni bir micro-tool üretirken tasarım sistemini, SEO yapısını ve statik derleme bütünlüğünü korumak için bu şablonu birebir uygula.

## 1. Standart Ekleme Akışı (Önerilen)

Çoğu araç `app/tools/[slug]/page.tsx` dinamik statik rotası ve `components/tools/tool-page-view.tsx` üzerinden otomatik olarak sunulur:

1. **Veri Kaydı Ekle:** `lib/tool-data/` altındaki uygun dosyaya (`font-tools.ts`, `calc-tools.ts`, `gen-tools.ts`, `caption-tools.ts`, `account-tools.ts`, `util-tools.ts` veya `visual-tools.ts`) yeni `ToolDef` kaydını ekle. `lib/tool-list.ts` içindeki `TOOLS` dizisinde yer aldığını doğrula.
2. **Widget Bağlantısı:**
   - Mevcut bir `ToolKind` (`calc`, `gen`, `font`, `caption` vb.) kullanıyorsan ilgili `widget` veya preset tanımını ekle.
   - Yeni bir interaktif bileşen gerekiyorsa:
     - `lib/tool-data/types.ts` içindeki `ToolKind` birleşimine yeni türü ekle.
     - `components/tools/<tool-slug>.tsx` dosyasını `'use client'` ile oluştur.
     - `components/tools/tool-page-view.tsx` içindeki `Widget` `switch (tool.kind)` bloğuna ve `STEPS` (veya `STUDIO_STEPS`) haritasına ekle.
3. **Doğrula:** `pnpm build` çalıştır ve `/tools/<slug>` rotasının statik olarak üretildiğini kontrol et.

## 2. `ToolDef` Şeması (`lib/tool-data/types.ts`)

```ts
{
  slug: 'platform-tool-name', // kebab-case, benzersiz URL: /tools/platform-tool-name
  kind: 'calc', // ToolKind değerlerinden biri
  group: 'Calculators', // Kategori başlığı
  platform: 'Instagram', // Instagram | TikTok | YouTube | X | Facebook | Discord | General
  name: 'Platform Tool Name',
  title: 'Platform Tool Name — Free Online Calculator', // ~50-60 karakter SEO başlığı
  h1: 'Platform Tool Name',
  description: 'Free tool description with clear user benefit (~140-155 chars).',
  intro: '2-3 concise sentences explaining what the tool solves and how fast it works.',
  tips: [
    'Actionable, concrete tip #1.',
    'Actionable, concrete tip #2.',
    'Actionable, concrete tip #3.',
  ],
  faqs: [
    { q: 'Practical question #1?', a: 'Clear, direct, honest answer.' },
    { q: 'Practical question #2?', a: 'Clear, direct, honest answer.' },
    { q: 'Practical question #3?', a: 'Clear, direct, honest answer.' },
    { q: 'Practical question #4?', a: 'Clear, direct, honest answer.' },
  ],
  widget: 'optional-widget-id',
  about: [
    'Optional 1-2 short paragraphs adding domain context without fluff.',
  ],
}
```

## 3. Tasarım Sistemi ve UI Kuralları

- **Yalnızca Tailwind v4 Tema Tokenları:** `bg-background`, `bg-card`, `text-foreground`, `text-muted-foreground`, `border-border`, `bg-primary`, `text-primary-foreground`, `text-success`, `text-warning` sınıflarını kullan. Sabit hex/rgb renkler kullanma.
- **Bileşenler ve İkonlar:** Butonlar için `@/components/ui/button`, ikonlar için `lucide-react` kullan.
- **Düzen:** Mobil uyumlu (mobile-first), tek bakışta anlaşılır giriş/çıkış kartları (`rounded-xl border border-border bg-card p-6`).
- **İstemci Tarafı Çalışma:** Araç hesaplama/üretim mantığı mümkün olduğunca tarayıcıda (`'use client'`) anlık çalışmalı, gereksiz API bağımlılığı eklememelidir.

## 4. Widget İskeleti (`components/tools/<tool-slug>.tsx`)

```tsx
'use client'

import { useState } from 'react'
import { Copy, Check } from 'lucide-react'
import { Button } from '@/components/ui/button'

export function ExampleMicroTool() {
  const [input, setInput] = useState('')
  const [copied, setCopied] = useState(false)

  const result = input.trim()

  const handleCopy = async () => {
    if (!result) return
    await navigator.clipboard.writeText(result)
    setCopied(true)
    setTimeout(() => setCopied(false), 1800)
  }

  return (
    <section className="rounded-xl border border-border bg-card p-6 space-y-4">
      <label className="block space-y-2">
        <span className="text-sm font-medium text-foreground">Input</span>
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Enter value..."
          className="w-full rounded-lg border border-border bg-background px-3 py-2 text-sm text-foreground focus:outline-none focus:ring-2 focus:ring-primary"
        />
      </label>

      {result && (
        <div className="flex items-center justify-between rounded-lg border border-border bg-muted/40 p-4">
          <span className="text-sm font-medium text-foreground">{result}</span>
          <Button variant="outline" size="sm" onClick={handleCopy}>
            {copied ? <Check className="h-4 w-4" /> : <Copy className="h-4 w-4" />}
            <span className="ml-1.5">{copied ? 'Copied' : 'Copy'}</span>
          </Button>
        </div>
      )}
    </section>
  )
}
```

## 5. SEO ve Meta Kuralları

- Standart araçlar `app/tools/[slug]/page.tsx` üzerinden otomatik olarak `buildToolsMetadata` (canonical `/tools/<slug>`, OG `/tools-og-card.png`) ve `ToolPageView` içindeki JSON-LD (`SoftwareApplication`, `FAQPage`, `BreadcrumbList`) şemalarını alır.
- Özel sayfa (`app/tools/<slug>/page.tsx`) oluşturuyorsan:
  - `@/components/tools/tool-seo` içinden `buildToolsMetadata({ title, description, canonicalPath: '/tools/<slug>' })` kullan.
  - `SoftwareApplication`, `FAQPage` ve `BreadcrumbList` JSON-LD scriptlerini ekle.
  - Sayfa altına `<RelatedCreatorTools currentSlug="<slug>" />` ekle.

## 6. Teslim Öncesi Kontrol Listesi

- [ ] `slug` benzersiz ve kebab-case formatında.
- [ ] `lib/tool-list.ts` içinde araç görünüyor.
- [ ] Sabit renk kodu yok; yalnızca `app/globals.css` tokenları kullanıldı.
- [ ] İngilizce metinler doğal, net ve abartısız.
- [ ] `pnpm build` hatasız tamamlandı.
