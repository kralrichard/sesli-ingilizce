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
4. **Sonuç** — en iyi 5 cümle, ses uyumu yüzdesiyle listelenir.

Ölçüm (22 Türkçe-yazımlı test cümlesi): **1. seçenek %59 doğru, 5 seçenek içinde %100 doğru**, ilk sorgu ~200 ms.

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

Bağımlılık yok, derleme yok — `index.html` dosyasını açman yeterli.
Konuşma tanıma için **Chrome / Edge / Android Chrome** ve internet gerekir; desteklenmeyen tarayıcıda
metin kutusuna duyduğun gibi yazarak (örn. "vır ar yu from") aynı sonucu alırsın.
