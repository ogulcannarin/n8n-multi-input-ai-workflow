## n8n Telegram AI Assistant (Template)

Bu repo, n8n üzerinde Telegram tetikleyicili bir AI asistan akışının temizlenmiş (sanitize) şablonunu içerir.

### İçerik
- `workflow.template.json`: Kimlik bilgilerinden arındırılmış akış dosyası (GitHub'a uygundur).
- `.gitignore`: Özel/yerel dosyaları dışlar.

### Gereksinimler
- n8n (1.50+ önerilir)
- Gerekli düğümler: Telegram, OpenAI (LangChain), Gmail Tool, Google Calendar Tool, Switch, Set

### Kurulum (n8n içinde)
1. `workflow.template.json` dosyasını içe aktarın (Import).
2. n8n UI'da aşağıdaki kimlik bilgilerini oluşturun ve düğümlere atayın:
   - Telegram API Bot Token
   - OpenAI API Key
   - Gmail OAuth2
   - Google Calendar OAuth2
3. Google Calendar düğümlerindeki e‑posta adresini kendi takvim hesabınızla güncelleyin.
4. Hafıza (Simple Memory) `sessionKey` alanı sohbet bazlıdır: `={{ $('Telegram Trigger').item.json.message.chat.id }}` (dokunmayın).

### Notlar ve İpuçları
- Ses mesajı transkripsiyonu için Telegram "Get a file" düğümünde indirme (download) seçeneğini etkinleştirin ve transcribe düğümünün binary kaynağını bu dosyaya yönlendirin.
- Telegram karakter sınırına takılmamak için uzun yanıtları bölmeyi düşünebilirsiniz.
- Kişisel verileri ve token'ları asla repoya koymayın. Bu şablon zaten kimlik bilgilerini içermez.

### Güvenlik
- Bu repoya gizli anahtar eklemeyin.
- Yayınladıktan sonra n8n tarafında webhook/credential döndürmeleri yapmanız önerilir.

### Lisans
MIT


