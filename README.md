# Sesli İngilizce

Mikrofona İngilizce konuş — nasıl telaffuz edersen et. Uygulama **"Şunu mu demek istediniz?"** diye
5 seçenek çıkarır; birini seçince telaffuzunu dinlersin veya o cümlenin geçtiği **gerçek film sahnelerini** izlersin.

Canlı: https://kralrichard.github.io/sesli-ingilizce/

## Nasıl çalışıyor?

1. **Kulak** — tarayıcının konuşma tanıması (Web Speech API).
   - **Türkçe kulak (varsayılan)**: `tr-TR` ile dinler. Türk aksanıyla söylenen İngilizceyi
     "vır ar yu from" gibi Türkçe yazıya döker — bizim istediğimiz de tam olarak bu.
   - **İngilizce kulak**: `en-US/en-GB` ile dinler, gerçek İngilizce sonuç verirse doğrudan kullanılır.
2. **Fonetik eşleştirme** — duyulan metin ve sözlükteki 130.346 kelime *aynı ses alfabesine* çevrilir
   (`A B C D F G H J K L M N P R S T V W X Y Z`, `W` = "th" sesi). Karışan sesler ucuzdur:
   `th↔d` 0.15, `v↔w` 0, `s↔z` 0.15, `t↔d` 0.3 … Ağırlıklı Damerau-Levenshtein ile en yakın kelimeler bulunur.
3. **Bağlam** — 60.000 ikili kelime (bigram) modeli, "where **are** you" ile "where **or** you"
   arasında doğru olanı seçer. Kelime sınırları da düzeltilir (Viterbi ışın araması).
4. **Gerçek cümle kontrolü** — bir dizilimin Türkçe karşılığı sözlükte varsa o gerçekten kurulan bir
   cümledir; sıralamada öne alınır. "For use the toilet" değil, **"Where is the toilet"** kazanır.
5. **Sonuç** — en iyi 5 cümle, Türkçe anlamlarıyla birlikte listelenir.

Seçtiğin cümlede: tam Türkçe çevirisi (varsa), yoksa kelime kelime karşılıklar; kelimeye dokununca
o kelimenin okunuşu + Türkçesi.

Ölçüm (motorun hiç görmediği 20 Türkçe-yazımlı cümle): **1. seçenek 15/20 doğru, 5 seçenek içinde 17/20**,
ilk sorgu ~220 ms, tekrarı önbellekten anında.

## Kelime eklemek

İki yolu var:

- **Uygulamadan:** sayfanın altındaki "❓ Ses algılanmıyorsa / kelime eklemek istersen" bölümünü aç,
  kutuya kelimeyi yaz, **➕ Ekle**. Anında sözlüğe girer, tarayıcıya kaydedilir.
- **Kalıcı olarak:** `words.js` dosyasının sonuna, `` ` `` işaretinden önce her satıra bir kelime ekle:

```
...
crackskull
cracksman
senin-yeni-kelimen
`;
```

Sıralama önemlidir: **liste sıklık sırasındadır**, başa eklenen kelime "daha sık" sayılır ve
eşitlikte kazanır. Sık kullanılacak bir kelimeyi listenin başlarına, nadir olanı sonuna koy.

İkili kelime kalıpları için aynı şey `bigrams.js` için de geçerli (`kelime1 kelime2`, her satırda bir tane).

## Dosyalar

| Dosya | İçerik |
|---|---|
| `index.html` | Tüm uygulama: arayüz, ses tanıma, fonetik motor |
| `words.js` | 130.346 kelime, sıklık sırasında (Norvig frekans listesi ∩ dwyl/english-words) |
| `bigrams.js` | 60.000 ikili kelime, sıklık sırasında (Norvig count_2w) |
| `tr.js` | 60.010 cümle çevirisi + 33.149 kelime anlamı — **sonradan, arka planda yüklenir** |

`tr.js` 3,5 MB'tır (sıkıştırılmış ~1,3 MB) ve uygulama açıldıktan *sonra* yüklenir; o gelene kadar
uygulama zaten çalışır, Türkçe karşılıklar birkaç saniye içinde belirir.

Bağımlılık yok, derleme yok — `index.html` dosyasını açman yeterli.
Konuşma tanıma için **Chrome / Edge / Android Chrome** ve internet gerekir; desteklenmeyen tarayıcıda
metin kutusuna duyduğun gibi yazarak (örn. "vır ar yu from") aynı sonucu alırsın.

## Kaynaklar ve lisanslar

- Cümle çevirileri: [Tatoeba](https://tatoeba.org) — CC-BY 2.0 (France)
- Kelime anlamları: [FreeDict](https://freedict.org) `eng-tur` 0.3 — GPL-2.0 (sık kullanılan
  ~150 kelimenin karşılığı elle düzeltildi; sözlük "i = fusel oil" gibi karşılıklar veriyordu)
- Kelime ve ikili frekansları: [Norvig ngrams](https://norvig.com/ngrams/) ·
  kelime listesi: [dwyl/english-words](https://github.com/dwyl/english-words)
