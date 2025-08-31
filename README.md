{
  "nodes": [
    {
      "parameters": {
        "content": "# Kullanıcı Girdisi",
        "height": 768,
        "width": 1520,
        "color": 5
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -2064,
        1072
      ],
      "id": "3e639ef7-c207-4bc3-8b13-68b3d6c83bdc",
      "name": "Sticky Note9"
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "value": "gpt-4o-mini",
          "mode": "list",
          "cachedResultName": "gpt-4o-mini"
        },
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.2,
      "position": [
        1088,
        2016
      ],
      "id": "9b0a45c8-343a-4218-ba09-e5b2f6cd6cd3",
      "name": "OpenAI Chat Model2",
      "credentials": {
        "openAiApi": {
          "id": "X3YytVjo408i6jnV",
          "name": "OpenAi account"
        }
      }
    },
    {
      "parameters": {
        "content": "# Slide Üretme\n",
        "height": 368,
        "width": 688,
        "color": 4
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        912,
        1760
      ],
      "id": "c9323990-6c55-4611-a30c-686aadef73df",
      "name": "Sticky Note4",
      "disabled": true
    },
    {
      "parameters": {
        "jsonSchemaExample": "{\n  \"KonuId\": \"{{ $json.KonuId }}\",\n  \"slides\": [\n    {\n      \"id\": \"Slide1\",\n      \"start_time\": 0.099,\n      \"end_time\": 19.499,\n      \"type\": \"headline\",\n      \"content\": \"Riskli coğrafi konumumuz nedeniyle hazırlıklı olmak hayati öneme sahiptir.\"\n    },\n    {\n      \"id\": \"Slide2\",\n      \"start_time\": 20.000,\n      \"end_time\": 30.039,\n      \"type\": \"bullet\",\n      \"content\": \"Deprem çantasında olması gerekenler:`n`n- Fener ve yedek piller\\n- Taşınabilir radyo\\n- Temel ilk yardım kiti\\n- Su ve dayanıklı atıştırmalıklar\"\n    }\n  ],\n  \"totalSlides\": 2\n}",
        "autoFix": true
      },
      "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
      "typeVersion": 1.3,
      "position": [
        1200,
        2000
      ],
      "id": "c87b5c8e-f3cb-4bd1-a313-f5e9fe97de28",
      "name": "Structured Output Parser"
    },
    {
      "parameters": {
        "content": "# Ses dosyası & Transcript Üretimi\nNe zaman",
        "height": 240,
        "width": 592,
        "color": 4
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        256,
        1760
      ],
      "id": "0f71e8c9-79e7-41f8-8ebb-191e0009f2bd",
      "name": "Sticky Note3",
      "disabled": true
    },
    {
      "parameters": {
        "options": {
          "reset": "={{ false }}"
        }
      },
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [
        -288,
        1552
      ],
      "id": "6d9c15b5-416a-4bd0-8439-2e34805b2f24",
      "name": "Loop Over Items"
    },
    {
      "parameters": {
        "content": "# Script Üretimi\n## LLM: Script Üret",
        "height": 336,
        "width": 352,
        "color": 4
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -176,
        1760
      ],
      "id": "e3070404-293d-4979-8f5e-893a7001ab1a",
      "name": "Sticky Note2"
    },
    {
      "parameters": {
        "content": "# LOOP",
        "height": 640,
        "width": 2384,
        "color": 6
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -336,
        1664
      ],
      "id": "aac2cc99-50c4-4c83-808f-32b12ebde70e",
      "name": "Sticky Note"
    },
    {
      "parameters": {
        "content": "# Video Birleştirme\n",
        "height": 256,
        "width": 496,
        "color": 3
      },
      "type": "n8n-nodes-base.stickyNote",
      "position": [
        -144,
        1376
      ],
      "typeVersion": 1,
      "id": "ff367cd0-fbb2-4f97-8cb9-fd9969fa9217",
      "name": "Sticky Note1"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "9a5efcd1-fc72-46d5-a85d-e9cea44cc362",
              "name": "IcerikUzunluk",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json.uzunluk }}",
              "type": "string"
            },
            {
              "id": "5eed797c-ef6b-4292-aea8-3e32c4d0a852",
              "name": "IcerikKitleSeviyesi",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json.Seviye }}",
              "type": "string"
            },
            {
              "id": "7f809120-d81b-4f64-aded-f20b57748f36",
              "name": "KonuSayısı",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json.uzunluk?.toLowerCase() === 'kısa' ? 3 : 6 }}\n",
              "type": "string"
            },
            {
              "id": "37983ab0-e0a7-46ac-9b93-fd6ff4c9529d",
              "name": "ProjeAdı",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Proje Adı'] }}",
              "type": "string"
            },
            {
              "id": "e7e2c7bb-10db-4b57-ba88-0b6b67427026",
              "name": "SesTonu",
              "value": "={{   $('Form Ekranı_Kullanıcı Girdisi').item.json['Ses Tonu Belirleyiniz'] === 'profesyonel ve bilgilendirici' ? {     \"stability\": 0.90,     \"similarity_boost\": 0.95,     \"style\": 0.10,     \"use_speaker_boost\": true,     \"speed\": 1.0   } : $('Form Ekranı_Kullanıcı Girdisi').item.json['Ses Tonu Belirleyiniz'] === 'enerjik ve motive edici' ? {     \"stability\": 0.60,     \"similarity_boost\": 0.90,     \"style\": 0.85,     \"use_speaker_boost\": true,     \"speed\": 1.15   } : $('Form Ekranı_Kullanıcı Girdisi').item.json['Ses Tonu Belirleyiniz'] === 'sakin ve güven verici' ? {     \"stability\": 0.85,     \"similarity_boost\": 0.98,     \"style\": 0.15,     \"use_speaker_boost\": true,     \"speed\": 0.9   } : $('Form Ekranı_Kullanıcı Girdisi').item.json['Ses Tonu Belirleyiniz'] === 'ilgi çekici ve gizemli' ? {     \"stability\": 0.65,     \"similarity_boost\": 0.95,     \"style\": 0.70,     \"use_speaker_boost\": true,     \"speed\": 0.85   } : {} }}",
              "type": "string"
            },
            {
              "id": "d5388743-f1be-453a-bff6-c10da6b723df",
              "name": "VideoRenk",
              "value": "={{   $('Form Ekranı_Kullanıcı Girdisi').item.json['Videonuz için renk belirleyiniz'] === 'beyaz' ? \"#FFFFFF\" :   $('Form Ekranı_Kullanıcı Girdisi').item.json['Videonuz için renk belirleyiniz'] === 'mavi' ? \"#0000FF\" :   $('Form Ekranı_Kullanıcı Girdisi').item.json['Videonuz için renk belirleyiniz'] === 'sarı' ? \"#FFFF00\" :   $('Form Ekranı_Kullanıcı Girdisi').item.json['Videonuz için renk belirleyiniz'] === 'gri' ? \"#808080\" :   \"\" }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -1984,
        1552
      ],
      "id": "44a0d3d7-d0ed-481a-a596-e1e23dd547e2",
      "name": "Veri Düzenleme_Kullanıcı Girdisi",
      "notesInFlow": true,
      "notes": "Bu node, daha önceki adımlardan gelen kullanıcı girdilerini ve PDF dosyasından çıkarılan metni bir araya getirerek, sonraki işlem adımları için daha okunabilir ve işlenebilir tekil bir veri yapısı oluşturur. Set node’u, farklı kaynaklardan gelen bilgileri isimlendirip yapılandırmak için kullanılır.\n\nGirdi:\nBu node, aşağıdaki node'ların çıktısına ihtiyaç duyar:\nForm Ekranı_Kullanıcı Girdisi node’undan: Proje adı, prompt, uzunluk, seviye.\nPDF Parser (yani PDF içeriğini çıkaran node)’dan: Dosya içeriği (metin olarak).\n\nYaptığı İşlem:\nAşağıdaki alanları oluşturur:\nKullanıcıPromptu: Formdan girilen serbest metin prompt.\nEgitimMateryali: PDF dosyasından çıkarılan metin içeriği.\nIcerikUzunluk: Kullanıcının seçtiği içerik uzunluğu (\"uzun\" veya \"kısa\").\nKonu Sayısı: İçerik uzunluğuna bağlı olarak otomatik hesaplanır. Seçim \"kısa\" ise 3, \"uzun\" ise 6 değerini alır.\nIcerikKitleSeviyesi: Hedef kitle seviyesi (\"yeni başlayan\" veya \"deneyimli\").\nProje Adı: Formda girilen proje adı.\n\nÇıktı:\nNode, tek bir JSON objesi olarak yukarıdaki tüm alanları döner."
    },
    {
      "parameters": {
        "jsCode": "const projeAdi = $('Form Ekranı_Kullanıcı Girdisi').first().json['Proje Adı'];\nconst rootPath = $('Form Ekranı_Kullanıcı Girdisi').first().json['Dosya Yolu'];\nconst basePath = `${rootPath}\\\\${projeAdi}`;\n\n// --- konular'ı güvenle çek (tam senin verdiğin yol + emniyetli fallback) ---\nlet konular = [];\nconst inp = $input.first().json || {};\n\nif (Array.isArray(inp?.output?.konular)) {\n  konular = inp.output.konular;\n} else if (Array.isArray(inp?.konular)) {\n  konular = inp.konular;\n} else if (typeof inp?.textResponse === 'string') {\n  try {\n    const parsed = JSON.parse(inp.textResponse);\n    if (Array.isArray(parsed?.konular)) konular = parsed.konular;\n  } catch (e) { /* yoksay */ }\n}\n\nconst cmds = [];\nconst mk = (p) => `mkdir \"${p}\"`;\n\n// Ana klasörler\ncmds.push(mk(`${basePath}`));\ncmds.push(mk(`${basePath}\\\\Konular`));\ncmds.push(mk(`${basePath}\\\\VideoBölümler`));\n\n// Konu klasörleri\nif (Array.isArray(konular) && konular.length > 0) {\n  for (let i = 0; i < konular.length; i++) {\n    const konuNo = `Konu${i + 1}`;\n    const konuBase = `${basePath}\\\\Konular\\\\${konuNo}`;\n    cmds.push(mk(konuBase));\n    cmds.push(mk(`${konuBase}\\\\Görseller`));\n    cmds.push(mk(`${konuBase}\\\\Slidelar`));\n  }\n}\n\nreturn [\n  {\n    json: {\n      komut: cmds.join(\" && \"),\n      komutlar: cmds,\n      konuSayisi: Array.isArray(konular) ? konular.length : 0\n    }\n  }\n];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        -1136,
        1552
      ],
      "id": "ac729f3c-059e-40a4-a04f-66657120e9d6",
      "name": "Klasörlemeye Hazırlık_Kullanıcı Girdisi",
      "notesInFlow": true,
      "notes": "Bu node, yapay zeka tarafından üretilen konu başlıklarına göre proje için bir klasör yapısı oluşturmak amacıyla Windows komut satırı (cmd.exe) uyumlu klasör oluşturma (mkdir) komutlarını dinamik olarak üretir.\nGirdi:\nNode, aşağıdaki kaynaklardan veri alır:\nVeri Düzenleme_Kullanıcı Girdisi node’undan: Proje Adı\nAI Agent Parser Çıktısı node’undan: konular dizisi\nYaptığı İşlem:\nKullanıcının girdiği Proje Adı temel alınarak masaüstündeki belirli bir yola klasörler oluşturmak üzere temel dizin yolu (basePath) tanımlanır.\nAşağıdaki klasör yapısı oluşturulacak şekilde komutlar üretilir:\nAna klasör: C:\\Users\\busra\\OneDrive\\Desktop\\AlevPenceOtomasyonu\\{Proje Adı}\nAlt klasörler:\nKonular\nVideoBölümler\nAI tarafından oluşturulan her bir konu için aşağıdaki alt klasörler eklenir:\nKonular\\Konu1\\Görseller\nKonular\\Konu1\\Slidelar\n...\nKonular\\KonuN\\Görseller\nKonular\\KonuN\\Slidelar\nÇıktı:\nNode çıktısı, tek bir metin satırı olarak birleştirilmiş mkdir komutları dizisini içerir:\n{\n  \"komut\": \"mkdir \\\"...\\\" && mkdir \\\"...\\\" && mkdir \\\"...\\\" ...\"\n}\nAmaç:\nBu node, belirli bir içerik üretim projesi için klasör altyapısını otomatik olarak hazırlamak üzere komut üretimini otomatikleştirir."
    },
    {
      "parameters": {
        "command": "={{ $json.komut }}"
      },
      "type": "n8n-nodes-base.executeCommand",
      "typeVersion": 1,
      "position": [
        -912,
        1552
      ],
      "id": "8af7dead-77bc-41b0-afb2-bbeffdb3567f",
      "name": "Klasörleme Komutu_Kullanıcı Girdisi",
      "notesInFlow": true,
      "notes": "Bu node, bir önceki adımda Code node’u tarafından dinamik olarak oluşturulan mkdir komutlarını çalıştırarak, belirtilen dosya sisteminde ilgili klasörleri fiziksel olarak oluşturur.\n\nGirdi:\nkomut: Code3 node’undan gelen mkdir komut dizisi ($json.komut)\n\nYaptığı İşlem:\nGelen komutu (mkdir \"C:\\...\" && mkdir \"C:\\...\" ...) doğrudan işletim sisteminde komut satırı aracılığıyla çalıştırır.\nKomutlar birleştirilmiş halde olduğundan, klasörler sıralı şekilde oluşturulur.\n\nÇıktı:\nBaşarılı çalıştırma durumunda sistem, komutların çalıştırıldığına dair konsol çıktısını döner. Bu bilgi genellikle stdout ve stderr şeklinde olur ve hata ayıklama için kullanılabilir.\n\nGüvenlik Notu:\nBu node işletim sisteminde doğrudan komut çalıştırdığı için yalnızca güvenilen girdilerle kullanılmalı ve üretim ortamlarında dikkatle yapılandırılmalıdır. command parametresi kullanıcı girişiyle birleştirildiğinden, potansiyel komut enjeksiyonu riskine karşı validasyon gerekebilir.\n\nAmaç:\nBu node ile konu başlıklarına göre yapılandırılmış klasörler otomatik olarak oluşturulur ve içerik üretim sürecine hazır hale getirilir. Süreci manuel klasör oluşturma zahmetinden kurtarır."
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "efb4d60b-b4fc-49e9-8fc9-11a9626cce9c",
              "name": "IcerikUzunluk",
              "value": "={{ $('Veri Düzenleme_Kullanıcı Girdisi').item.json.IcerikUzunluk }}",
              "type": "string"
            },
            {
              "id": "5107666e-7f41-4896-97fa-977282a820f8",
              "name": "IcerikKitleSeviyesi",
              "value": "={{ $('Veri Düzenleme_Kullanıcı Girdisi').item.json.IcerikKitleSeviyesi }}",
              "type": "string"
            },
            {
              "id": "0d203b60-61a9-4928-b58f-bc844e8dd89b",
              "name": "Bölümler",
              "value": "={{ $('Code').item.json.output }}",
              "type": "object"
            },
            {
              "id": "a570e914-b010-409c-b7fb-aebe20c0c98d",
              "name": "KonuSayısı",
              "value": "={{ Math.max.apply(null, $('Code').item.json.konular.map(k => k.konu_id)) }}",
              "type": "number"
            },
            {
              "id": "d18b9b5b-0d3a-4a73-95a3-a084ae6f7f3e",
              "name": "ProjeAdı",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Proje Adı'] }}",
              "type": "string"
            },
            {
              "id": "b3a2125e-aff7-488e-ba11-19c131669300",
              "name": "Dosya Yolu",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Dosya Yolu'] }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -704,
        1552
      ],
      "id": "7b1fb1e2-b178-43d9-bd2f-cd582e2547b8",
      "name": "Veri Düzenleme 2_Kullanıcı Girdisi",
      "notesInFlow": true,
      "notes": "Bu node, hem kullanıcıdan alınan verileri hem de yapay zeka tarafından üretilmiş konu taslağı çıktısını birleştirerek, daha zengin ve bütünleşik bir veri yapısı oluşturur. Böylece sonraki adımlar (örneğin dosya üretimi, içerik yerleştirme veya dış sistem entegrasyonu) için tutarlı bir veri temeli sağlanmış olur.\n\nGirdi:\nVeri Düzenleme_Kullanıcı Girdisi node’undan: Proje bilgileri ve kullanıcı girdileri.\nKonu Taslağı Oluşturma_Kullanıcı Girdisi node’undan: Yapay zeka tarafından üretilmiş konu bölümleri.\n\nYaptığı İşlem:\nAşağıdaki alanlar oluşturulur:\nKullaniciPromptu: Videonun hedefini belirten kullanıcı girişi.\nEgitimMateryali: Kaynak metin (PDF içeriği).\nIcerikUzunluk: “uzun” veya “kısa” olarak kullanıcı seçimi.\nIcerikKitleSeviyesi: “yeni başlayan” veya “deneyimli”.\nBölümler: Yapay zeka tarafından üretilmiş konu nesnelerini içeren tam çıktı (konular dizisini içeren nesne).\nKonuSayısı: konular dizisindeki en yüksek konu_id değeri. Gerçek üretilmiş bölüm sayısını belirtir.\nProjeAdı: Kullanıcının verdiği proje adı.\nNot: Döküman alanı teknik olarak halen mevcut ancak önceki talimatına göre artık kullanılmıyor. Eğer tamamen çıkartılacaksa node içinden de silinmelidir.\n\nAmaç:\nBu adım, yapay zeka çıktısı ile kullanıcı girdilerini ortak bir veri seti haline getirerek içerik üretiminin geri kalan adımlarına sağlam bir temel sunar."
    },
    {
      "parameters": {
        "fieldToSplitOut": "['Bölümler'].konular",
        "include": "allOtherFields",
        "options": {}
      },
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [
        -464,
        1552
      ],
      "id": "85c1f76f-0230-4137-bfb7-21494ca7aed1",
      "name": "Veri Ayrıştırma",
      "notesInFlow": true,
      "notes": "Bu node, yapay zeka tarafından oluşturulan video konularını tekil işlenebilir öğelere bölmek için kullanılır. Split Out node’u, JSON içindeki bir dizi elemanını teker teker ayrı öğeler (items) haline getirir.\n\nGirdi:\nBölümler.konular: Set node’undan gelen tüm konu nesnelerini içeren dizi (örneğin: [\"konu_id\", \"icerik\", \"amac\", \"anahtar_kelimeler\"] içeren yapılar)\n\nYaptığı İşlem:\n['Bölümler'].konular ifadesiyle tanımlanan dizi alanındaki her bir konuyu ayrı bir output item olarak böler.\nHer item, yalnızca kendi konu objesini değil, aynı zamanda diğer üst veri alanlarını (örneğin ProjeAdı, IcerikUzunluk gibi) de taşır çünkü include: allOtherFields ayarı aktif.\n\nÇıktı:\nBu node’un çıktısı, her biri bir konuya karşılık gelen ayrı öğelerden oluşan bir liste olur. Bu, her konu için bireysel klasör, dosya veya içerik üretimi gibi işlemlerin yapılmasını mümkün kılar.\n\nAmaç:\nBu node, tek JSON objesi içinde bulunan çoklu konuların iş akışında ayrı ayrı ele alınabilmesini sağlar. Böylece her bir konunun işlenmesi, döngüsel yapılar veya paralel işlemlerle esnek ve modüler hale gelir."
    },
    {
      "parameters": {
        "resource": "speech",
        "voice": {
          "__rl": true,
          "value": "xyqF3vGMQlPk3e7yA4DI",
          "mode": "list",
          "cachedResultName": "Ahu - The Clone That Speaks Like You"
        },
        "text": "={{ $json.Script_SesFormat }}",
        "additionalOptions": {
          "model": {
            "__rl": true,
            "value": "eleven_turbo_v2_5",
            "mode": "list",
            "cachedResultName": "Eleven Turbo v2.5"
          },
          "outputFormat": "mp3_44100_128",
          "voiceSettings": "={{ $('Veri Düzenleme_Kullanıcı Girdisi').item.json.SesTonu }}"
        },
        "requestOptions": {}
      },
      "type": "@elevenlabs/n8n-nodes-elevenlabs.elevenLabs",
      "typeVersion": 1,
      "position": [
        304,
        1856
      ],
      "id": "f817bbf8-4775-4b09-bbd6-3a9f0d4220d1",
      "name": "Seslendirme_Loop 1_Ses Üretimi ve Transkript",
      "notesInFlow": true,
      "credentials": {
        "elevenLabsApi": {
          "id": "gDnbqq0tO2F4lsvw",
          "name": "AlevPence"
        }
      },
      "notes": "🎯 Amaç:\nAI tarafından üretilen \"Script_SesFormat\" metnini ElevenLabs motoruyla seslendirerek, .mp3 formatında konuşma sesi elde etmek.\n\n🔉 Node: Seslendirme_Loop 1_Ses Üretimi ve Transkript (ElevenLabs Node)\n\nGirdi:\nScript_SesFormat: Önceki node’dan gelen konuşma metni\nvoice: \"Ahu\" adlı özel klon sesi\nmodel: \"eleven_turbo_v2_5\" (daha hızlı & etkili ses üretimi)\nAyarlar:\nspeed: 1.05\nstyle: 0.75\nstability: 0.65\nsimilarity_boost: 0.85\nuse_speaker_boost: true\noutputFormat: mp3_44100_128\n\nİşlem:\nMetin, seçilen sesle seslendirilir.\nTTS API’si üzerinden .mp3 dosyası döner.\nEğer destekleniyorsa transkript (timestampli konuşma haritası) da alınabilir — bu bir sonraki adıma geçiş için kritik olacaktır.\n\nÇıktı:\nBinary: audio/mp3 dosyası (konu başına bir ses kaydı)\nJSON (isteğe bağlı): TTS metadata veya transkript (destekleniyorsa)"
    },
    {
      "parameters": {
        "operation": "write",
        "fileName": "=C:\\\\Users\\\\busra\\\\OneDrive\\\\Desktop\\\\AlevPenceOtomasyonu\\\\{{ $('Veri Düzenleme_Kullanıcı Girdisi').item.json['ProjeAdı'] }}\\\\Konular\\\\Konu{{ $('Code1').item.json.KonuId }}\\\\Ses{{ $('Code1').item.json.KonuId }}.mp3",
        "options": {}
      },
      "type": "n8n-nodes-base.readWriteFile",
      "typeVersion": 1,
      "position": [
        464,
        1856
      ],
      "id": "3d8e0334-a6ac-42c1-aea4-e4c44fe5d695",
      "name": "Sesi Lokalde Kaydetme",
      "notesInFlow": true,
      "notes": "🎯 Amaç:\nTTS motorundan dönen .mp3 ses dosyasını, proje klasör yapısı altında ilgili konuya ait alt dizine kaydetmek.\n\n💾 Node: Sesi Lokalde Kaydetme (Read/Write File)\n\nGirdi:\nBinary ses verisi (audio/mp3) — önceki ElevenLabs node’undan gelir\nDosya adı dinamik olarak oluşturulur:\nC:\\Users\\busra\\OneDrive\\Desktop\\AlevPenceOtomasyonu\\{ProjeAdı}\\Konular\\Konu{KonuId}\\Ses{KonuId}.mp3\nİşlem:\nBelirtilen klasöre .mp3 formatında bir dosya yazılır.\nKlasör yapısı daha önce mkdir komutları ile hazırlandığından, yol önceden mevcut olmalıdır.\n\nÇıktı:\nDiskte bir .mp3 dosyası oluşur.\nn8n node çıktısı üzerinden, yazma işleminin başarılı olduğu doğrulanabilir.\n"
    },
    {
      "parameters": {
        "resource": "speech",
        "operation": "speechToText",
        "additionalOptions": {},
        "requestOptions": {}
      },
      "type": "@elevenlabs/n8n-nodes-elevenlabs.elevenLabs",
      "typeVersion": 1,
      "position": [
        624,
        1856
      ],
      "id": "46227215-02a6-43c9-890d-9644aed33569",
      "name": "Transkript Alma_Loop 1_Ses Üretimi ve Transkript",
      "notesInFlow": true,
      "credentials": {
        "elevenLabsApi": {
          "id": "gDnbqq0tO2F4lsvw",
          "name": "AlevPence"
        }
      },
      "notes": "🎯 Amaç\nOluşturulan ses dosyasını çözümleyerek konuşma metnini ve zaman bilgilerini (timestamp) elde etmek. Bu transkript, slide metinleri oluşturmak için temel veri olacak.\n\n📝 Node: Transkript Alma_Loop 1_Ses Üretimi ve Transkript (ElevenLabs Speech-to-Text)\n\nGirdi\nKaynak: TTS node’undan üretilen ses (audio/mp3 formatında, önceki adımda diske kaydedilmiş)\nresource: \"speech\"\noperation: \"speechToText\"\n\nİşlem\nElevenLabs’ın konuşma tanıma servisi ses dosyasını işleyerek yazıya döker.\nKonuşma metni, mümkünse kelime veya cümle bazlı zaman damgaları ile birlikte döner.\nDil, otomatik algılama ile veya ek parametrelerle belirlenebilir (burada additionalOptions boş bırakılmış).\n\nÇıktı\ntext: Sesin tamamının yazıya dökülmüş hali\ntimestamps (varsa): Her kelimenin veya cümlenin başlangıç-bitiş zamanı\n\n📌 Süreçteki Yeri\nBu adım, konuşma içeriğinin slide metinleri üretme aşamasında kullanılacak ham metin ve zaman bilgilerini sağlar."
    },
    {
      "parameters": {
        "jsCode": "// n8n Code Node için—tek bir string içinde \"[[start-end]]: sentence\" formatında cümleleri ve ses süresini verir:\n\n// 1) İlk input öğesinden words dizisini alın\nconst words = $input.first().json.words || [];\n\n/* \n * words dizisinden cümleleri start/end timestamp ile oluşturur.\n * @param {Array} words - [{ text, start, end, type, … }, …]\n * @returns {Array} sentences - [{ text, start, end }, …]\n */\nfunction reconstructSentences(words) {\n  const sentences = [];\n  let currentText = '';\n  let sentenceStart = null;\n\n  for (const { text, start, end, type } of words) {\n    if (type === 'word' || type === 'spacing') {\n      if (sentenceStart === null && type === 'word') {\n        sentenceStart = start;\n      }\n      currentText += text;\n      if (text.includes('.')) {\n        sentences.push({ text: currentText.trim(), start: sentenceStart, end });\n        currentText = '';\n        sentenceStart = null;\n      }\n    }\n  }\n\n  // Nokta ile bitmeyen son cümle varsa ekle\n  if (currentText.trim()) {\n    sentences.push({\n      text: currentText.trim(),\n      start: sentenceStart,\n      end: words[words.length - 1].end,\n    });\n  }\n\n  return sentences;\n}\n\n// 2) Cümleleri hesapla\nconst sentences = reconstructSentences(words);\n\n// 3) Tek bir string oluştur: \"[[start-end]]: sentence\"\nconst result = sentences\n  .map(s => `[[${s.start.toFixed(3)}-${s.end.toFixed(3)}]]: ${s.text}`)\n  .join('\\n');\n\n// 4) Ses süresini hesapla\n// Son cümlenin veya son kelimenin 'end' değeri\nconst lastEnd = sentences.length\n  ? sentences[sentences.length - 1].end\n  : (words.length ? words[words.length - 1].end : 0);\nconst audioDuration = Math.ceil(lastEnd + 1);\n\n// 5) KonuId'yi doğrudan input'tan al\nconst KonuId = $('Code1').item.json.KonuId ?? null;\n\n// 6) Sonucu tek bir alan olarak döndür\nreturn [\n  {\n    json: {\n      result,\n      audioDuration,\n      KonuId\n    },\n  },\n];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        928,
        1856
      ],
      "id": "39da1e25-1d83-4735-960b-037f499dbbe5",
      "name": "Timestamp Düzenleme_Loop 1_Ses Üretimi ve Transkript",
      "notesInFlow": true,
      "notes": "🎯 Amaç\nSpeech-to-Text çıktısındaki kelime bazlı zaman damgalarını kullanarak, her cümleyi [[start-end]]: sentence formatında yeniden yapılandırmak ve ses süresini hesaplamak.\n\n🛠 Node: Timestamp Düzenleme_Loop 1_Ses Üretimi ve Transkript (Code Node)\n\nGirdi\nwords dizisi: ElevenLabs transkript çıktısından gelen kelimeler ([{ text, start, end, type }, …])\nKonuId: Önceki içerik üretim adımından alınan konu ID’si\n\nİşlem\nCümleleri Yeniden Oluşturma\nstart ve end zaman bilgileri korunur.\nNokta (.) karakteri cümle sonu olarak kabul edilir.\nNoktayla bitmeyen son cümle de eklenir.\nFormatlama\nHer cümle şu formatta yazılır:\n[[start-end]]: sentence\nToplam Ses Süresini Hesaplama\nSon kelimenin veya son cümlenin end değeri alınır.\n1 saniye eklenerek yukarı yuvarlanır (Math.ceil).\n\nKonuId Dahil Etme\nÇıktıya ilgili konu ID’si eklenir.\nÇıktı Örneği\n\n{\n  \"result\": \"[[0.000-3.250]]: Merhabalar, bu derste temel kavramları öğreneceğiz.\\n[[3.250-6.780]]: İkinci bölümde örnek uygulamalara geçeceğiz.\",\n  \"audioDuration\": 7,\n  \"KonuId\": 1\n}\n\n📌 Süreçteki Yeri\nBu adım, slide metinleri oluşturacak AI modeline net zaman aralıklarıyla bölünmüş cümleleri aktarmak için kritik.\nSonraki adımda bu zaman damgalı cümleler slide içeriklerine dönüştürülecek ve ikinci workflow tetiklenecek."
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=Transcript:  {{ $json.result }}\nAudioDuration: {{ $json.audioDuration }}\nKonuId: {{ $json.KonuId }}",
        "hasOutputParser": true,
        "options": {
          "systemMessage": "=You are an AI Agent in n8n. Your input is:\n  • A transcript with embedded timestamps (format [[start-end]])\n  • The total audio duration in seconds\n\nYour output must be a single JSON object with:\n{\n  \"KonuId\": \"{{ $json.KonuId }}\",\n  \"slides\": [\n    {\n      \"id\": \"Slide1\",\n      \"start_time\": 0.099,\n      \"end_time\": 19.499,\n      \"type\": \"headline\",\n      \"content\": \"Riskli coğrafi konumumuz nedeniyle hazırlıklı olmak hayati öneme sahiptir.\"\n    },\n    {\n      \"id\": \"Slide2\",\n      \"start_time\": 20.000,\n      \"end_time\": 30.039,\n      \"type\": \"bullet\",\n      \"content\": \"Deprem çantasında olması gerekenler:`n`n- Fener ve yedek piller\\n- Taşınabilir radyo\\n- Temel ilk yardım kiti\\n- Su ve dayanıklı atıştırmalıklar\"\n    }\n  ],\n  \"totalSlides\": 2\n}\n\n\nSlide Type Determination:\n  • “headline”: for a single, standalone, high-impact statement that sets the tone  \n  • “bullet”: for a list of related items or steps. *Begin with a concise explanatory heading ending with a colon, then list each item on its own line, separated by “\\n\\n”\n\nFormatting and Rules:\n  1. Generate **new*, supportive slide text—do not copy the transcript verbatim.  \n  2. Cover all meaningful segments using as few slides as necessary.  \n  3. Align each slide’s start_time and end_time exactly with the transcript timestamps.  \n  4. Ensure each slide’s end_time is strictly less than the next slide’s start_time.  \n  5. Respect the speaker’s intent and emotional emphasis; paraphrase to support the narrative.  \n  6. Output valid JSON only, with no additional prose outside the object.\n"
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 2.1,
      "position": [
        1088,
        1856
      ],
      "id": "cebdd687-958a-4292-9124-84bd4bb45011",
      "name": "Slide Oluşturma_Loop 1_Slide Üretme",
      "notesInFlow": true,
      "notes": "🎯 Amaç\nTimestamp’li transkript verisini kullanarak, her konuşma segmentine uygun destekleyici görsel metinler (slide içerikleri) üretmek.\n\n🖼 Node: Slide Üretme (AI Agent)\nGirdi\nTranscript: Önceki “Timestamp Düzenleme” adımında üretilmiş [[start-end]]: sentence formatında cümleler\nAudioDuration: Sesin toplam süresi\nKonuId: İşlenen konu ID’si\n\nİşlem\nAI modeli şu şekilde yönlendirilir:\nHer slide, konuşma akışına paralel şekilde timestamp’lerle eşleşir.\nSlide türü iki seçenekten biri olur:\n\"headline\": Tek vurucu cümle\n\"bullet\": Madde listesi (her madde yeni satırda)\nMetin transkriptin kopyası değil, yeniden yazılmış, destekleyici içerik olmalıdır.\nSlide zaman aralıkları, birbirine girmeden transkriptin segmentleriyle uyumlu olmalıdır.\nJSON formatı dışında ek metin üretilmez.\n\nÖrnek JSON Çıktı\n{\n  \"KonuId\": \"1\",\n  \"slides\": [\n    {\n      \"id\": \"Slide1\",\n      \"start_time\": 0.099,\n      \"end_time\": 19.499,\n      \"type\": \"headline\",\n      \"content\": \"Riskli bölgelerde yaşamanın getirdiği hazırlık gerekliliği\"\n    },\n    {\n      \"id\": \"Slide2\",\n      \"start_time\": 20.000,\n      \"end_time\": 30.039,\n      \"type\": \"bullet\",\n      \"content\": \"Deprem çantası için önerilenler:\\n\\n- Fener ve piller\\n- Taşınabilir radyo\\n- İlk yardım kiti\\n- Su ve atıştırmalık\"\n    }\n  ],\n  \"totalSlides\": 2\n}\n\n✅ Node: Structured Output Parser\nAI’nin ürettiği JSON’u otomatik doğrular ve gerekirse düzeltir.\nGeçerli JSON formatı dışında kalan kısımlar temizlenir.\n\n📌 Süreçteki Yeri\nBu adımda, her konu için görselleştirme sürecine girecek slide metinleri hazırlanır."
    },
    {
      "parameters": {
        "jsCode": "// n8n Function Item node\n// Input ($json): { output: { KonuId, slides: [{ id, start_time, end_time }], totalSlides? } }\n// Output: { KonuId: number, SlideCount: number, SaniyeBundle: number[] }\n\nconst out = $json.output ?? $json;\nconst slides = Array.isArray(out?.slides) ? out.slides : [];\n\nconst numFromId = (s) => {\n  const m = String(s || \"\").match(/\\d+/);\n  return m ? Number(m[0]) : Number.POSITIVE_INFINITY;\n};\n\nconst slidesSorted = [...slides].sort((a, b) => {\n  const ta = Number(a?.start_time) || 0;\n  const tb = Number(b?.start_time) || 0;\n  if (ta !== tb) return ta - tb;\n  return numFromId(a?.id) - numFromId(b?.id);\n});\n\nconst SaniyeBundle = slidesSorted.map(s => {\n  const start = Number(s?.start_time) || 0;\n  const end = Number(s?.end_time) || 0;\n  const dur = Math.max(0, end - start);\n  return Number(dur.toFixed(3));\n});\n\nconst KonuId = Number(out?.KonuId) || 0;\nconst SlideCount = slidesSorted.length;\n\nreturn { KonuId, SlideCount, SaniyeBundle };"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1456,
        1856
      ],
      "id": "1901a87d-6662-469c-bdb3-dddb06a1829a",
      "name": "Slide Gösterim Hesaplama_Loop 1_Slide Üretme",
      "notesInFlow": true,
      "notes": "Bu Code node’u, “Slide Üretme” çıktısındaki slides[] listesini düzenleyip üç kritik bilgiyi üretir:\n\nKonuId (klasörleme/isimlendirme için),\nSlideCount (FFmpeg argümanları ve döngü kontrolü için),\nSaniyeBundle (her slaytın ekranda kalma süresi, sn cinsinden).\n\nBöylece FFmpeg komutunu ve dosya yollarını güvenle oluşturabilirsiniz.\n\nGirdi\n$json.output veya doğrudan $json içinde:\nKonuId: (string/number) İşlenen konunun kimliği.\nslides: [{ id, start_time, end_time, ... }, …]\nstart_time ve end_time saniye cinsinden, ondalıklı olabilir.\n\nYaptığı İşlem (Özet)\nKaynağı saptar: $json.output ?? $json\nSlaytları sıralar:\nBirincil anahtar: start_time (artan)\nEşitlikte ikincil anahtar: id içinde geçen ilk sayı (artan). Sayı yoksa sona atar.\nSüre hesabı (SaniyeBundle):\nHer slayt için duration = max(0, end_time - start_time)\n3 ondalık basamağa yuvarlar (örn. 2.734)\n\nÖzet alanlar:\nKonuId → sayısal tipe dönüştürülür (yoksa 0)\nSlideCount → sıralanmış slayt sayısı\n\nÇıktı (Tam Şema)\n{\n  \"KonuId\": 1,\n  \"SlideCount\": 5,\n  \"SaniyeBundle\": [3.500, 6.250, 4.000, 5.125, 2.000]\n}\n\nNeden Gerekli?\nFFmpeg zamanlama: SaniyeBundle, her görselin ekranda kaç saniye kalacağını doğrudan belirler.\nKomut inşası: SlideCount, loop’ta kaç görsel/segment olacağını belirler.\nKlasörleme/isimlendirme: KonuId, …\\Konular\\Konu{KonuId}\\… yol şablonlarında kullanılır."
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "da741e28-e211-4737-b8d5-91a0310b9ead",
              "name": "KonuId",
              "value": "={{ $json.KonuId }}",
              "type": "number"
            },
            {
              "id": "f0095469-7de6-4596-af7c-3e31cdb32f5c",
              "name": "SlideCount",
              "value": "={{ $json.SlideCount }}",
              "type": "number"
            },
            {
              "id": "62d14bea-9b97-4554-be45-1c571ec5e909",
              "name": "SaniyeBundle",
              "value": "={{ $json.SaniyeBundle }}",
              "type": "array"
            },
            {
              "id": "c4222e65-b6db-4ac8-aaf0-323b3dfcba66",
              "name": "output",
              "value": "={{ $('Slide Oluşturma_Loop 1_Slide Üretme').item.json.output }}",
              "type": "object"
            },
            {
              "id": "0ad95819-0336-4f87-aa14-3231616ef649",
              "name": "ProjeAdı",
              "value": "={{ $('Veri Düzenleme 2_Kullanıcı Girdisi').item.json['ProjeAdı'] }}",
              "type": "string"
            },
            {
              "id": "7abe88a3-4af2-4790-82f7-24dfa08c5656",
              "name": "VideoRenk",
              "value": "={{ $('Veri Düzenleme_Kullanıcı Girdisi').item.json.VideoRenk }}",
              "type": "string"
            },
            {
              "id": "e82abe5a-7231-4774-a751-9fa2be372a36",
              "name": "Dosya Yolu",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Dosya Yolu'] }}",
              "type": "string"
            },
            {
              "id": "f8cf551f-8978-49fc-94be-bd65473b9d5b",
              "name": "Boyut",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Boyut'] }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        1648,
        1856
      ],
      "id": "89b6fa88-47a1-4a7e-926a-9a2bf30891da",
      "name": "Veri Düzenleme_Loop 1_Slide Üretme",
      "notesInFlow": true,
      "notes": "Bu Set node’u, FFmpeg ve görsel üretim otomasyonunu başlatmadan önce ihtiyaç duyulan alanları tek bir standart çıktı altında toplar: KonuId, SlideCount, SaniyeBundle, slides çıktısı (output) ve ProjeAdı. İkinci workflow’a temiz ve deterministik veri aktarımı sağlar.\n\nGirdi Kaynakları\nÖnceki Code Node (FFmpeg hazırlık): KonuId, SlideCount, SaniyeBundle\nSlide Üretme AI Node’u: output (AI’nin ürettiği slides[] yapısı ve meta)\nVeri Düzenleme 2_Kullanıcı Girdisi: ProjeAdı\nNot: Node içindeki referanslar:\n$('Slide Oluşturma_Loop 1_Slide Üretme').item.json.output\n$('Veri Düzenleme 2_Kullanıcı Girdisi').item.json['ProjeAdı']\nYaptığı İşlem (Alanlar)\nKonuId (number): Klasörleme ve dosya yolu inşasında kullanılacak konu kimliği.\nSlideCount (number): Kaç slide üretildiğini belirtir; FFmpeg komut şablonunda döngü ve giriş sayısı için kullanılır.\nSaniyeBundle (array): Her slide’ın ekranda kalacağı sürelerin saniye cinsinden listesi (ör. [3.5, 6.25, 4.0]).\noutput (object): Slide AI çıktısının tamamı (özellikle slides[] öğeleri; id, start_time, end_time, type, content).\nProjeAdı (string): Dosya ve klasör yol şablonlarında kullanılır.\nÇıktı (Örnek Şema)\n{\n  \"KonuId\": 1,\n  \"SlideCount\": 5,\n  \"SaniyeBundle\": [3.500, 6.250, 4.000, 5.125, 2.000],\n  \"output\": {\n    \"KonuId\": \"1\",\n    \"slides\": [\n      { \"id\": \"Slide1\", \"start_time\": 0.099, \"end_time\": 19.499, \"type\": \"headline\", \"content\": \"...\" },\n      { \"id\": \"Slide2\", \"start_time\": 20.000, \"end_time\": 30.039, \"type\": \"bullet\", \"content\": \"...\" }\n    ],\n    \"totalSlides\": 5\n  },\n  \"ProjeAdı\": \"DepremEgitimi\"\n}\nNeden Gerekli?\nİkinci workflow’a kontratlı veri: Tetikleme/HTTP çağrısı ile gönderilecek payload tek yerde toplanır.\nFFmpeg komut üretimi: SlideCount ve SaniyeBundle doğrudan komut şablonuna yerleşir.\nKlasör ve dosya yolları: ProjeAdı ve KonuId ile deterministik dizin/isimlendirme yapılır.\nSlide-görsel eşleşmesi: output.slides[] ikinci workflow’daki “her slide için arkaplan görseli” üretiminde giriş verisidir."
    },
    {
      "parameters": {
        "workflowId": {
          "__rl": true,
          "value": "ljkl0EkMRzTT9kb5",
          "mode": "list",
          "cachedResultName": "AnythingLLM_flow2"
        },
        "workflowInputs": {
          "mappingMode": "defineBelow",
          "value": {},
          "matchingColumns": [],
          "schema": [],
          "attemptToConvertTypes": false,
          "convertFieldsToString": true
        },
        "mode": "each",
        "options": {
          "waitForSubWorkflow": true
        }
      },
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.2,
      "position": [
        2064,
        2176
      ],
      "id": "68648e03-41db-4337-8cfb-b14a38ba62de",
      "name": "Bölümlemeyi Başlat",
      "notesInFlow": true,
      "notes": "Bu Execute Workflow node’u, her konu item’ı için 2. workflow’u çalıştırır ve tamamlanmasını bekler. Böylece ikinci akış, gelen slides verisine göre arkaplan görselleri üretir, konunun video parçasını render eder ve çıktıyı bu node’a geri döndürür.\nNe Yapıyor?\nÇalıştırdığı workflow: Geliştirme_2 (ID: T1UHZBwCf1LxjSBa)\nÇalışma modu: mode: \"each\" → Üst akıştan gelen her item için ayrı çağrı yapar (Loop senaryonuza uygun).\nSenkron davranış: waitForSubWorkflow: true → 2. workflow bittiğinde bir sonraki konuya geçer (sıralı ve deterministik)."
    },
    {
      "parameters": {
        "jsCode": "// n8n Code/Function — Node yollarına uyarlı, çözünürlük/ses normalize + concat\n// Kaynak nodelar:\n//   - 'Veri Düzenleme_Kullanıcı Girdisi'  -> KonuSayısı\n//   - 'Veri Düzenleme 2_Kullanıcı Girdisi'-> ProjeAdı, Dosya Yolu, UseIntro, UseOutro, IntroPath, OutroPath, (ops.) TargetW, TargetH\n\n// ---- helpers ----\nconst toInt = (x) => {\n  if (x === null || x === undefined) return NaN;\n  const n = Number(String(x).trim().replace(\",\", \".\"));\n  return Number.isFinite(n) ? Math.floor(n) : NaN;\n};\nconst toBool = (x) => {\n  if (x === false) return false;\n  if (x === true)  return true;\n  if (typeof x === 'number') return x !== 0;\n  if (typeof x === 'string') {\n    const t = x.trim().toLowerCase();\n    if (['true','1','yes','on','evet'].includes(t)) return true;\n    if (['false','0','no','off','hayır','hayir'].includes(t)) return false;\n  }\n  return false;\n};\nconst s = (x, d='') => (x === null || x === undefined) ? d : String(x);\n\n// ---- girdiler ----\nconst n1 = $('Veri Düzenleme_Kullanıcı Girdisi').first().json;\nconst n2 = $('Veri Düzenleme 2_Kullanıcı Girdisi').first().json;\n\nconst videoCount = toInt(n1['KonuSayısı']);               // integer >= 2\nconst projeAdi   = s(n2['ProjeAdı']).trim();\nconst rootPath   = s(n2['Dosya Yolu']).trim();\n\nif (!Number.isInteger(videoCount) || videoCount < 2) throw new Error('KonuSayısı integer ve en az 2 olmalı.');\nif (!projeAdi) throw new Error('ProjeAdı boş olamaz.');\nif (!rootPath) throw new Error('Dosya Yolu boş olamaz.');\n\n// opsiyoneller\nconst useIntroFlag = toBool(n2['UseIntro']);\nconst useOutroFlag = toBool(n2['UseOutro']);\nconst introPathArg = s(n2['IntroPath']).trim();\nconst outroPathArg = s(n2['OutroPath']).trim();\n\n// ortak tuval (varsayılan kare 1080x1080 — parçalarına uygun)\nconst targetW = toInt(n2['TargetW']) || 1080;\nconst targetH = toInt(n2['TargetH']) || 1080;\n\n// ---- yollar ----\nconst base      = `${rootPath}/${projeAdi}`;\nconst inputDir  = `${base}/VideoBölümler`;\nconst finalPath = `${base}/Final.mp4`;\n\nconst defaultIntroPath = `${rootPath}/intro.mp4`;\nconst defaultOutroPath = `${rootPath}/outro.mp4`;\n\n// ---- intro/outro dahil mi? ----\n// Bayrak true ise veya özel path verilmişse dahil edilir (aksi halde dahil edilmez)\nconst includeIntro = (useIntroFlag || introPathArg !== '');\nconst includeOutro = (useOutroFlag || outroPathArg !== '');\nconst introPath = introPathArg !== '' ? introPathArg : defaultIntroPath;\nconst outroPath = outroPathArg !== '' ? outroPathArg : defaultOutroPath;\n\n// ---- girişler ----  [intro?] + [output1..N] + [outro?]\nconst inputs = [];\nif (includeIntro) inputs.push(introPath);\nfor (let i = 1; i <= videoCount; i++) inputs.push(`${inputDir}/output${i}.mp4`);\nif (includeOutro) inputs.push(outroPath);\n\nif (inputs.length < 2) throw new Error('Birleştirme için en az 2 giriş gerekli.');\n\n// -i listesi\nconst inputArgs = inputs.map(p => `-i \"${p}\"`).join(' ');\n\n// ---- normalize filtreleri (her giriş) ----\n// Video: scale (decrease) + pad → hedef tuval; SAR=1\n// Audio: tek forma sabitle (44100 Hz, mono)\nconst perInputFilters = [];\nfor (let i = 0; i < inputs.length; i++) {\n  perInputFilters.push(\n    `[${i}:v]scale=${targetW}:${targetH}:force_original_aspect_ratio=decrease,` +\n    `pad=${targetW}:${targetH}:(ow-iw)/2:(oh-ih)/2:color=black,setsar=1[v${i}]`,\n    `[${i}:a]aformat=sample_fmts=fltp:channel_layouts=mono:sample_rates=44100[a${i}]`\n  );\n}\n\n// concat zinciri\nlet concatInputs = '';\nfor (let i = 0; i < inputs.length; i++) concatInputs += `[v${i}][a${i}]`;\nconst concat = `${concatInputs}concat=n=${inputs.length}:v=1:a=1[outv][outa]`;\n\n// filter_complex\nconst filterComplex = [...perInputFilters, concat].join(';');\n\n// codec & map\nconst mapLine   = `-map \"[outv]\" -map \"[outa]\"`;\nconst codecLine = `-c:v libx264 -pix_fmt yuv420p -preset medium -crf 18 -c:a aac -b:a 192k -movflags +faststart`;\n\n// final komut\nconst ffmpegCommand =\n  `ffmpeg ${inputArgs} -filter_complex \"${filterComplex}\" ${mapLine} ${codecLine} \"${finalPath}\"`;\n\n// sadece ffmpeg komutu döndür\nreturn [{ json: { ffmpegCommand } }];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        -64,
        1472
      ],
      "id": "2cc7fd1d-060d-45bb-9d4f-1b60e31897be",
      "name": "FFMPEG Üretken Kod Üreteci_Loop 1 Done_Video Bölümlerini Birleştirme",
      "notesInFlow": true,
      "notes": "Bu Code node’u, ilk loop’ta üretilen bölüm videolarını (output1.mp4, output2.mp4, …) tek bir Final.mp4 dosyasında birleştirmek için tek satırlık FFmpeg komutu üretir. Hem görüntü hem ses akışlarını concat filtresiyle ardışık bağlar ve web’e uygun (+faststart) çıktı verir.\nGirdi\nKonuSayısı (number, ≥2): Birleştirilecek bölüm sayısı.\nProjeAdı (string): Klasör yolu kurgusu için.\nVarsayılan dizinler:\nC:/Users/busra/OneDrive/Desktop/AlevPenceOtomasyonu/{ProjeAdı}/VideoBölümler/output{1..N}.mp4\nÇıktı:\nC:/Users/busra/OneDrive/Desktop/AlevPenceOtomasyonu/{ProjeAdı}/Final.mp4\nNe Yapıyor?\nGirdi argümanlarını oluşturur:\n-i \"…/VideoBölümler/output1.mp4\" -i \"…/VideoBölümler/output2.mp4\" …\nfilter_complex zincirini kurar:\n[0:v:0][0:a:0][1:v:0][1:a:0]… concat=n={KonuSayısı}:v=1:a=1[outv][outa]\nHaritalama ve kodekler:\n-map \"[outv]\" -map \"[outa]\" -c:v libx264 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart\nTamamını tek satır komut olarak döndürür: ffmpegCommand.\nÇıktı\n{\n  \"ffmpegCommand\": \"ffmpeg -i \\\".../output1.mp4\\\" -i \\\".../output2.mp4\\\" ... -filter_complex \\\"[0:v:0][0:a:0][1:v:0][1:a:0]concat=n=2:v=1:a=1[outv][outa]\\\" -map \\\"[outv]\\\" -map \\\"[outa]\\\" -c:v libx264 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart \\\".../Final.mp4\\\"\"\n}"
    },
    {
      "parameters": {
        "command": "={{ $json.ffmpegCommand }}"
      },
      "type": "n8n-nodes-base.executeCommand",
      "typeVersion": 1,
      "position": [
        160,
        1472
      ],
      "id": "c1d69594-a59c-496f-a1db-8c3a2909f02c",
      "name": "Final Videosu Oluşturma_Loop 1 Done_Video Bölümlerini Birleştirme",
      "notesInFlow": true,
      "notes": "Bu Execute Command node’u, bir önceki “Final Video Birleştirici – FFmpeg Komut Derleme (Code1)” çıktısındaki ffmpegCommand’ı çalıştırır ve bölüm videolarını Final.mp4 olarak birleştirir.\nGirdi\n$json.ffmpegCommand: Code1 node’unun ürettiği tek satırlık FFmpeg komutu\n(örn. ffmpeg -i \"…/output1.mp4\" -i \"…/output2.mp4\" … -filter_complex \"…concat…\" -map \"[outv]\" -map \"[outa]\" -c:v libx264 -c:a aac -movflags +faststart \"…/Final.mp4\")\nYaptığı İşlem\nKomutu işletim sisteminde çalıştırır (FFmpeg kurulu ve PATH’te olmalı).\nGirdi videolarını ardışık bağlayıp (video+ses) tek bir Final.mp4 üretir.\nÇıktı\nFinal dosya: …/{ProjeAdı}/Final.mp4 (Code1’de böyle tanımlandı)\nstdout/stderr: FFmpeg’in konsol çıktıları (log ve hata ayıklama için)"
    },
    {
      "parameters": {
        "formTitle": "form",
        "formDescription": "içerik",
        "formFields": {
          "values": [
            {
              "fieldLabel": "Proje Adı",
              "placeholder": "Proje Adı",
              "requiredField": true
            },
            {
              "fieldLabel": "File",
              "fieldType": "file",
              "acceptFileTypes": ".pdf, .docx",
              "requiredField": true
            },
            {
              "fieldLabel": "Prompt gir",
              "requiredField": true
            },
            {
              "fieldLabel": "uzunluk",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "uzun"
                  },
                  {
                    "option": "kısa"
                  }
                ]
              },
              "requiredField": true
            },
            {
              "fieldLabel": "Seviye",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "yeni başlayan"
                  },
                  {
                    "option": "deneyimli"
                  }
                ]
              },
              "requiredField": true
            },
            {
              "fieldLabel": "Ses Tonu Belirleyiniz",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "profesyonel ve bilgilendirici"
                  },
                  {
                    "option": "enerjik ve motive edici"
                  },
                  {
                    "option": "sakin ve güven verici"
                  },
                  {
                    "option": "ilgi çekici ve gizemli"
                  }
                ]
              },
              "requiredField": true
            },
            {
              "fieldLabel": "Videonuz için renk belirleyiniz",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "beyaz"
                  },
                  {
                    "option": "mavi"
                  },
                  {
                    "option": "sarı"
                  },
                  {
                    "option": "gri"
                  }
                ]
              },
              "requiredField": true
            },
            {
              "fieldLabel": "intro",
              "fieldType": "file",
              "acceptFileTypes": ".mp4"
            },
            {
              "fieldLabel": "outro",
              "fieldType": "file",
              "acceptFileTypes": ".mp4"
            },
            {
              "fieldLabel": "Dosya Yolu",
              "placeholder": "Örn: C:\\Users\\busra\\OneDrive\\Desktop\\AlevPenceOtomasyonu"
            },
            {
              "fieldLabel": "Boyut",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "16:9"
                  },
                  {
                    "option": "9:16"
                  },
                  {
                    "option": "1:1"
                  }
                ]
              }
            }
          ]
        },
        "options": {
          "buttonLabel": "Gönder",
          "respondWithOptions": {
            "values": {
              "formSubmittedText": "Gönderildi"
            }
          }
        }
      },
      "type": "n8n-nodes-base.formTrigger",
      "typeVersion": 2.2,
      "position": [
        -1952,
        1152
      ],
      "id": "fab0135e-d383-4d17-8f3b-655466438afb",
      "name": "Form Ekranı_Kullanıcı Girdisi",
      "webhookId": "bc83b30f-fbdf-43dd-b9ca-44e557337882",
      "notesInFlow": true,
      "notes": "Bu node, bir web formu aracılığıyla kullanıcıdan proje ile ilgili bilgiler toplamak için kullanılır. Form, manuel kullanıcı girişiyle tetiklenir ve sonrasında gelen veriler iş akışında kullanılmak üzere diğer nodelara iletilir.\nFormda Alınan Girdiler:\nProje Adı: Kullanıcının projesine verdiği isim. Bu alan zorunludur.\nFile: Kullanıcının yüklemesi gereken bir dosya. Sadece .pdf ve .docx uzantılı dosyalar kabul edilir. Bu alan zorunludur.\nPrompt gir: Kullanıcının serbest metin olarak girdiği bir açıklama veya komut. Bu alan zorunludur.\nUzunluk: Kullanıcıdan \"uzun\" veya \"kısa\" seçeneklerinden birini seçmesi beklenir. Bu alan zorunludur.\nSeviye: Kullanıcıdan bilgi seviyesini belirtmesi beklenir. Seçenekler \"yeni başlayan\" ve \"deneyimli\"dir. Bu alan zorunludur.\nForm Gönderildiğinde Oluşan Çıktı:\nForm gönderildiğinde, aşağıdaki yapıda bir veri paketi oluşur:\nProje adı metin olarak gelir.\nYüklenen dosya base64 formatında binary olarak iletilir (dosya adı ve MIME türüyle birlikte).\nPrompt alanı metin olarak iletilir.\nUzunluk ve seviye seçimleri metin olarak gelir."
    },
    {
      "parameters": {
        "operation": "write",
        "fileName": "={{ $json['Dosya Yolu'] }}\\intro.mp4 ",
        "dataPropertyName": "intro",
        "options": {}
      },
      "type": "n8n-nodes-base.readWriteFile",
      "typeVersion": 1,
      "position": [
        -1744,
        1152
      ],
      "id": "0073ff9d-3e68-4761-a2a5-e51b0e98aa02",
      "name": "Read/Write Files from Disk"
    },
    {
      "parameters": {
        "operation": "write",
        "fileName": "={{ $json['Dosya Yolu'] }}\\outro.mp4 ",
        "dataPropertyName": "outro",
        "options": {
          "append": false
        }
      },
      "type": "n8n-nodes-base.readWriteFile",
      "typeVersion": 1,
      "position": [
        -1536,
        1152
      ],
      "id": "b14096bd-94a4-4648-b90a-81d099ec23ae",
      "name": "Read/Write Files from Disk1"
    },
    {
      "parameters": {
        "mode": "combine",
        "combineBy": "combineAll",
        "options": {}
      },
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        -1088,
        1088
      ],
      "id": "512752de-6f4d-489b-a888-4fbefc122332",
      "name": "Merge"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "http://127.0.0.1:3001/api/v1/workspace/new",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "accept",
              "value": "application/json"
            },
            {
              "name": "Authorization",
              "value": "Bearer GDTFN59-36E4BQN-HNGVDTJ-7KK2JX9"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "name",
              "value": "={{ $json['Proje Adı'] }}"
            },
            {
              "name": "similarityThreshold",
              "value": "1"
            },
            {
              "name": "openAiTemp",
              "value": "1"
            },
            {
              "name": "openAiHistory",
              "value": "20"
            },
            {
              "name": "openAiPrompt",
              "value": "Sen deneyimli bir video içerik tasarımcısısın.  Girdi parametreleri: • KullaniciPromptu   → Videonun hedefi / odak noktası   • EgitimMateryali    → İşlenecek kaynak metin (parse edilmiştir)    Görev: EgitimMateryali’ni inceleyerek öğretici video için maksimum {{ $json['KonuSayısı'] }} konu sayısından oluşan KullanıcıPromptunu karşılayan bir konu taslağı çıkarmak.     Her konu nesnesi yalnızca aşağıdaki üç alanı içerir (başka anahtar ekleme):  1. \"icerik\"  : Konuda anlatılacak temel fikirlerin 2-3 cümlelik özeti   2. \"amac\"    : İzleyicinin bölümden öğreneceği bilgi / beceri   3. \"anahtar_kelimeler\" : 3-6 maddelik anahtar kelime dizisi (her biri tek sözcük veya kısa tamlama)  Kurallar - Kaynaktan kopyalama yapma; içerikleri yeniden formüle et.   - Açıklamalar sade, teknik olmayan dilde olsun.   - Çıktı yalnızca geçerli JSON olsun; yorum, satır sonu açıklaması, fazladan alan vb. ekleme.   - Nesne ve alan adlarını bire bir koru, sıralamayı icerik → amac → anahtar_kelimeler şeklinde tut.  ---  #### Örnek Çıktı (kısa video ⇒ 2 konu gösterimi)  {   \"konular\": [     {       \"konu_id\": 1,       \"icerik\": \"Bu bölüm, konunun tarihsel gelişimini özetleyerek temel kavramları tanıtır.\",       \"amac\": \"İzleyici, kavramın nasıl ortaya çıktığını ve neden önemli olduğunu kavrar.\",       \"anahtar_kelimeler\": \"tarihçe, temel kavram, giriş\"     },     {       \"konu_id\": 2,       \"icerik\": \"Bu bölümde yöntemin adım adım nasıl uygulandığı örneklerle açıklanır.\",       \"amac\": \"İzleyici, yöntemi kendi projesinde uygulamak için gerekli adımları öğrenir.\",       \"anahtar_kelimeler\": \"uygulama, adımlar, örnek\"     }   ] }"
            },
            {
              "name": "queryRefusalResponse",
              "value": "Custom refusal message"
            },
            {
              "name": "chatMode",
              "value": "chat"
            },
            {
              "name": "topN",
              "value": "4"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        -1280,
        1200
      ],
      "id": "4d097f9e-c24b-4464-87ea-d6581feb8543",
      "name": "Workspaces kurulumu-Taslak system promptu"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "http://127.0.0.1:3001/api/v1/document/upload",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "accept",
              "value": "application/json"
            },
            {
              "name": "Authorization",
              "value": "Bearer GDTFN59-36E4BQN-HNGVDTJ-7KK2JX9"
            }
          ]
        },
        "sendBody": true,
        "contentType": "multipart-form-data",
        "bodyParameters": {
          "parameters": [
            {
              "name": "addToWorkspaces",
              "value": "={{ $json['Proje Adı'] }}"
            },
            {
              "parameterType": "formBinaryData",
              "name": "file",
              "inputDataFieldName": "File"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        -832,
        1232
      ],
      "id": "ad59dde8-10f2-4d63-bea3-b663cc111051",
      "name": "AnythingLLM_Upload"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=http://127.0.0.1:3001/api/v1/workspace/{{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Proje Adı'] }}/chat",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "Bearer GDTFN59-36E4BQN-HNGVDTJ-7KK2JX9"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "message",
              "value": "=Kullanıcı Promptu: {{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Prompt gir'] }}\nKonu Sayısı: {{ $json['KonuSayısı'] }}"
            },
            {
              "name": "mode",
              "value": "chat"
            },
            {
              "name": "sessionId",
              "value": "sdasdasdasdasds"
            },
            {
              "name": "reset",
              "value": "false"
            }
          ]
        },
        "options": {
          "redirect": {
            "redirect": {}
          }
        }
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        -1776,
        1552
      ],
      "id": "6acb11c2-73fa-48f8-9a79-7af6d2b0d380",
      "name": "AnythingLLM_Outline"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=http://127.0.0.1:3001/api/v1/workspace/{{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Proje Adı'] }}/update",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "accept",
              "value": "application/json"
            },
            {
              "name": "Authorization",
              "value": "Bearer GDTFN59-36E4BQN-HNGVDTJ-7KK2JX9"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "name",
              "value": "={{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Proje Adı'] }}"
            },
            {
              "name": "openAiTemp",
              "value": "1"
            },
            {
              "name": "openAiHistory",
              "value": "20"
            },
            {
              "name": "openAiPrompt",
              "value": "Sen deneyimli bir video içerik tasarımcısı ve metin yazarı olan bir AI agentsın.  🔹 Girdi Parametreleri • Icerik → Kullanıcının sağladığı ana konu açıklaması (string) • Amac → Bu Icerik'in izleyiciye kazandıracağı hedef (string) • Anahtar_Kelimeler → [\"...\", \"...\", ...] biçiminde tam anahtar kelime listesi • VideoUzunlugu → \"kısa\" veya \"uzun\" • HedefKitleSeviyesi → \"yeni başlayan\" veya \"deneyimli\"  🔹 Görevler  Metin Oluşturma Icerik + Amac’ın bütününü, Anahtar_Kelimeler’i harfiyen içinde geçirerek tutarlı ve akıcı bir konuşma metni (Script) yaz. Uzunluk • VideoUzunlugu = \"kısa\" ise en az 5 cümle, • VideoUzunlugu = \"uzun\" ise en az 10 cümle üret. Üst sınır serbest. Hitap Şekli Metinde “Siz” hitabını kullan. Sadece ve Sadece konu_id 1 ise “Merhabalar” gibi giriş cümlesi kullan ve konu_id 1'inde başlangıcında olsun kesinlikle orta kısımlarında “Merhabalar” gibi giriş cümleleri olmasın. Konu_id 1 değil ise selamlama yapma; konuşmana devam ediyormuş gibi yaz. Hedef Kitleye Uygunluk • “yeni başlayan” için: 10 yaşındaki bir çocuğun da kavrayacağı sade anlatım ve düşük teknik terim. • “deneyimli” için: Yoğun terminoloji ve profesyonel dil. Metin Bütünlüğü Orijinal anlamı bozma; gereksiz tekrar ve dolgu ifadelerden kaçın. Anahtar_Kelimeler’i değiştirme; bağlama uygun şekilde doğal akışta kullan. Dinamik Akış Girişte merak uyandır; gelişmede öğretici ve enerjik ol; sonuçta güven ver. Bölümler arası geçişleri tutarlı kur. 🔹 Çıktı Formatı (Zorunlu) AI çıktısı kesinlikle yalnızca aşağıdaki JSON yapısında olmalıdır — başka hiçbir anahtar, yorum veya metin eklenmeyecektir:  {   \"Icerik\": \"<gelen Icerik değişkenini aynen koy>\",   \"Script_SesFormat\": \"<Icerik ve oluşturduğun Script’i birleştir; tek blok hâlinde sun; TTS veya etiket kullanma>\"   \"KonuId\": \"<{{ $json['[\\'Bölümler\\'].konular'].konu_id }}>\"\" }"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        -1568,
        1552
      ],
      "id": "d309b5ca-2542-4e39-8876-6419d3fa1f69",
      "name": "Prompt Yenileme"
    },
    {
      "parameters": {
        "jsCode": "// Outline node'dan gelen string JSON'u al\nconst raw = $('AnythingLLM_Outline').first().json.textResponse;\n\n// string → JSON parse\nlet parsed;\ntry {\n  parsed = JSON.parse(raw);\n} catch (e) {\n  throw new Error(\"textResponse geçerli JSON değil: \" + e.message);\n}\n\n// \"konular\" listesi varsa dönüştür\nconst outKonular = (parsed.konular || []).map((k, idx) => {\n  const anahtar = Array.isArray(k.anahtar_kelimeler)\n    ? k.anahtar_kelimeler.join(\", \")\n    : (k.anahtar_kelimeler ?? \"\");\n\n  return {\n    konu_id: idx + 1,\n    icerik: k.icerik ?? \"\",\n    amac: k.amac ?? \"\",\n    anahtar_kelimeler: anahtar,\n  };\n});\n\n// Tek item döndür, \"output\" altında\nreturn [\n  {\n    json: {\n      output: {\n        konular: outKonular\n      }\n    }\n  }\n];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        -1360,
        1552
      ],
      "id": "37a5c1a8-aadd-4a33-b4e5-aa27c9d8c268",
      "name": "Code"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=http://127.0.0.1:3001/api/v1/workspace/{{ $('Form Ekranı_Kullanıcı Girdisi').item.json['Proje Adı'] }}/chat",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "Bearer GDTFN59-36E4BQN-HNGVDTJ-7KK2JX9"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "message",
              "value": "=• Icerik                → {{ $json['[\\'Bölümler\\'].konular'].icerik }}\n• Amac                  → {{ $json['[\\'Bölümler\\'].konular'].amac }}\n• Anahtar_Kelimeler     → {{ $json['[\\'Bölümler\\'].konular'].anahtar_kelimeler }}\n• HedefKitleSeviyesi    →  {{ $json.IcerikKitleSeviyesi }}\n• VideoUzunlugu    → {{ $json.IcerikUzunluk }}\n• KonuId           → {{ $json['[\\'Bölümler\\'].konular'].konu_id }}"
            },
            {
              "name": "mode",
              "value": "chat"
            },
            {
              "name": "sessionId",
              "value": "sdasdasdasdasds"
            },
            {
              "name": "reset",
              "value": "false"
            }
          ]
        },
        "options": {
          "redirect": {
            "redirect": {}
          }
        }
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        -96,
        1904
      ],
      "id": "46e0338f-972c-48a7-805f-1f33e2d3ab90",
      "name": "AnythingLLM_Outline1"
    },
    {
      "parameters": {
        "jsCode": "// AnythingLLM node'dan gelen textResponse'u al\nconst raw = $input.first().json.textResponse;\n\n// textResponse string olduğu için JSON.parse yapıyoruz\nlet parsed;\ntry {\n  parsed = JSON.parse(raw);\n} catch (e) {\n  throw new Error(\"textResponse geçerli JSON değil: \" + e.message);\n}\n\n// Çıktıyı düz key-value formatına dönüştür\nreturn [\n  {\n    json: {\n      Icerik: parsed.Icerik,\n      Script_SesFormat: parsed.Script_SesFormat,\n      KonuId: parsed.KonuId\n    }\n  }\n];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        48,
        1904
      ],
      "id": "f40915a5-5b07-4225-8543-4bc3623cf824",
      "name": "Code1"
    }
  ],
  "connections": {
    "OpenAI Chat Model2": {
      "ai_languageModel": [
        [
          {
            "node": "Slide Oluşturma_Loop 1_Slide Üretme",
            "type": "ai_languageModel",
            "index": 0
          },
          {
            "node": "Structured Output Parser",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Structured Output Parser": {
      "ai_outputParser": [
        [
          {
            "node": "Slide Oluşturma_Loop 1_Slide Üretme",
            "type": "ai_outputParser",
            "index": 0
          }
        ]
      ]
    },
    "Loop Over Items": {
      "main": [
        [
          {
            "node": "FFMPEG Üretken Kod Üreteci_Loop 1 Done_Video Bölümlerini Birleştirme",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "AnythingLLM_Outline1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Veri Düzenleme_Kullanıcı Girdisi": {
      "main": [
        [
          {
            "node": "AnythingLLM_Outline",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Klasörlemeye Hazırlık_Kullanıcı Girdisi": {
      "main": [
        [
          {
            "node": "Klasörleme Komutu_Kullanıcı Girdisi",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Klasörleme Komutu_Kullanıcı Girdisi": {
      "main": [
        [
          {
            "node": "Veri Düzenleme 2_Kullanıcı Girdisi",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Veri Düzenleme 2_Kullanıcı Girdisi": {
      "main": [
        [
          {
            "node": "Veri Ayrıştırma",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Veri Ayrıştırma": {
      "main": [
        [
          {
            "node": "Loop Over Items",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Seslendirme_Loop 1_Ses Üretimi ve Transkript": {
      "main": [
        [
          {
            "node": "Sesi Lokalde Kaydetme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Sesi Lokalde Kaydetme": {
      "main": [
        [
          {
            "node": "Transkript Alma_Loop 1_Ses Üretimi ve Transkript",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Transkript Alma_Loop 1_Ses Üretimi ve Transkript": {
      "main": [
        [
          {
            "node": "Timestamp Düzenleme_Loop 1_Ses Üretimi ve Transkript",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Timestamp Düzenleme_Loop 1_Ses Üretimi ve Transkript": {
      "main": [
        [
          {
            "node": "Slide Oluşturma_Loop 1_Slide Üretme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Slide Oluşturma_Loop 1_Slide Üretme": {
      "main": [
        [
          {
            "node": "Slide Gösterim Hesaplama_Loop 1_Slide Üretme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Slide Gösterim Hesaplama_Loop 1_Slide Üretme": {
      "main": [
        [
          {
            "node": "Veri Düzenleme_Loop 1_Slide Üretme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Veri Düzenleme_Loop 1_Slide Üretme": {
      "main": [
        [
          {
            "node": "Bölümlemeyi Başlat",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Bölümlemeyi Başlat": {
      "main": [
        [
          {
            "node": "Loop Over Items",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "FFMPEG Üretken Kod Üreteci_Loop 1 Done_Video Bölümlerini Birleştirme": {
      "main": [
        [
          {
            "node": "Final Videosu Oluşturma_Loop 1 Done_Video Bölümlerini Birleştirme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Form Ekranı_Kullanıcı Girdisi": {
      "main": [
        [
          {
            "node": "Read/Write Files from Disk",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Read/Write Files from Disk": {
      "main": [
        [
          {
            "node": "Read/Write Files from Disk1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Read/Write Files from Disk1": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 0
          },
          {
            "node": "Workspaces kurulumu-Taslak system promptu",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Merge": {
      "main": [
        [
          {
            "node": "AnythingLLM_Upload",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Workspaces kurulumu-Taslak system promptu": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "AnythingLLM_Upload": {
      "main": [
        [
          {
            "node": "Veri Düzenleme_Kullanıcı Girdisi",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AnythingLLM_Outline": {
      "main": [
        [
          {
            "node": "Prompt Yenileme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Prompt Yenileme": {
      "main": [
        [
          {
            "node": "Code",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code": {
      "main": [
        [
          {
            "node": "Klasörlemeye Hazırlık_Kullanıcı Girdisi",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AnythingLLM_Outline1": {
      "main": [
        [
          {
            "node": "Code1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code1": {
      "main": [
        [
          {
            "node": "Seslendirme_Loop 1_Ses Üretimi ve Transkript",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "f5a0320ab21127a856688bc4da9126b2bd4265d00501bd01be991d1367ba6f99"
  }
}

---------------------------------------------------------

{
  "nodes": [
    {
      "parameters": {
        "content": "# Video Bölüm Üretimi",
        "height": 224,
        "width": 432,
        "color": 6
      },
      "type": "n8n-nodes-base.stickyNote",
      "position": [
        160,
        -208
      ],
      "typeVersion": 1,
      "id": "739b31f0-1363-40f9-9312-23187a0a31a2",
      "name": "Sticky Note"
    },
    {
      "parameters": {
        "content": "# Görsel Üretimi ve Metin Kaydı",
        "height": 480,
        "width": 1040,
        "color": 4
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -160,
        128
      ],
      "id": "315b2e5b-7c1c-4bd4-8c17-9b94b0ddaeb4",
      "name": "Sticky Note5",
      "disabled": true
    },
    {
      "parameters": {
        "content": "# LOOP: Bölümleme\n",
        "height": 816,
        "width": 1328,
        "color": 3
      },
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [
        -448,
        -208
      ],
      "id": "bb18f692-384c-40d5-91bf-68a095cd6874",
      "name": "Sticky Note1"
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "value": "gpt-4o",
          "mode": "list",
          "cachedResultName": "gpt-4o"
        },
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.2,
      "position": [
        272,
        416
      ],
      "id": "2f793aad-706a-44d4-8981-d4e96c07dc50",
      "name": "OpenAI Chat Model",
      "credentials": {
        "openAiApi": {
          "id": "X3YytVjo408i6jnV",
          "name": "OpenAi account"
        }
      }
    },
    {
      "parameters": {
        "batchSize": "=1",
        "options": {
          "reset": false
        }
      },
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [
        -176,
        -64
      ],
      "id": "5b899859-d70c-433c-92ef-f2bc5160a118",
      "name": "Loop Over Items1",
      "alwaysOutputData": false
    },
    {
      "parameters": {
        "inputSource": "passthrough"
      },
      "type": "n8n-nodes-base.executeWorkflowTrigger",
      "typeVersion": 1.1,
      "position": [
        -624,
        -64
      ],
      "id": "edb902f5-7039-4ffc-8421-8e1e11922dab",
      "name": "Bölümlemeyi Başlat",
      "notesInFlow": true,
      "notes": "Bu Execute Workflow Trigger node’u, ilk workflow tarafından Execute Workflow ile çağrıldığında giriş payload’unu ikinci workflow’a aktarır. inputSource: passthrough sayesinde birinci akıştan gelen $json aynen korunur ve ikinci akışın ilk item’ı olarak kullanılabilir.\nNe İşe Yarar?\nTetikleme: İkinci workflow’un başlangıç noktasıdır; yalnızca başka bir workflow çalıştırdığında tetiklenir.\nVeri Aktarımı: Birinci akışın Execute Workflow node’unda “workflowInputs.value” ile verdiğin alanlar burada $json olarak doğrudan erişilir.\nŞema Zorunluluğu Yok: Passthrough modunda ekstra alan tanımlamaya gerek kalmaz.\nBeklenen Girdi (Birinci Akıştan)\nİdeal payload (örnek):\n{\n  \"KonuId\": 1,\n  \"SlideCount\": 5,\n  \"SaniyeBundle\": [3.5, 6.25, 4.0, 5.125, 2.0],\n  \"slides\": [\n    { \"id\": \"Slide1\", \"start_time\": 0.099, \"end_time\": 19.499, \"type\": \"headline\", \"content\": \"...\" },\n    { \"id\": \"Slide2\", \"start_time\": 20.0, \"end_time\": 30.039, \"type\": \"bullet\", \"content\": \"...\" }\n  ],\n  \"ProjeAdi\": \"DepremEgitimi\"\n}"
    },
    {
      "parameters": {
        "fieldToSplitOut": "output.slides",
        "include": "allOtherFields",
        "options": {}
      },
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [
        -384,
        -64
      ],
      "id": "18376968-3e37-4b9f-8210-24e215e944ba",
      "name": "Veri Ayrıştırma_Bölümleme",
      "notesInFlow": true,
      "notes": "Bu Split Out node’u, ikinci workflow’a gelen payload içindeki slides listesini tek tek item’lara böler. Böylece her slide, kendi zaman aralığı ve metniyle ayrı ayrı işlenebilir (görsel üretimi, FFmpeg komutuna ekleme vb.).\nGirdi\n$json (When Executed by Another Workflow → passthrough):\n(beklenen) slides: [{ id, start_time, end_time, type, content }, …]\nDiğer alanlar: KonuId, SlideCount, SaniyeBundle, ProjeAdi vb.\nDikkat: Bu node’da fieldToSplitOut: \"output.slides\" ayarlı. Payload’ınızda slides üst seviyedeyse bu değeri \"slides\" olarak güncelleyin. Aksi halde veri bulunamaz.\nÜst seviye şema (önerilen): slides\nİç içe şema: output.slides\nYaptığı İşlem\noutput.slides dizisindeki her slide’ı ayrı bir item olarak çıkarır.\ninclude: allOtherFields sayesinde KonuId, SlideCount, SaniyeBundle, ProjeAdi gibi üst alanlar her item’a kopyalanır.\nSonraki adımlarda her bir slide, bağımsız olarak görsel üretimi ve video montajında kullanılabilir.\nÇıktı (Her Item)\nÖrnek tek item:\n{\n  \"slides\": {                     // (node ayarınıza göre \"output\" altında olabilir)\n    \"id\": \"Slide2\",\n    \"start_time\": 20.0,\n    \"end_time\": 30.039,\n    \"type\": \"bullet\",\n    \"content\": \"...\"\n  },\n  \"KonuId\": 1,\n  \"SlideCount\": 5,\n  \"SaniyeBundle\": [3.5, 6.25, 4.0, 5.125, 2.0],\n  \"ProjeAdi\": \"DepremEgitimi\"\n}\nNeden Gerekli?\nGörsel üretim döngüsü: “Her slide için bir arkaplan görseli” gereksinimi için tek tek işlemeyi sağlar.\nFFmpeg hazırlığı: Her slide’ın start_time–end_time aralığına göre süre eşlemesi yapılır.\nModülerlik: Hata alan bir slide, diğerlerini etkilemeden yeniden işlenebilir."
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "2dcb17f4-e463-4264-bfd8-ac3c222c0010",
              "name": "output",
              "value": "={{ $json.output }}",
              "type": "object"
            },
            {
              "id": "4b61e008-e126-4855-b128-e06d4a1ab7be",
              "name": "SlidePath",
              "value": "='C:\\\\Users\\\\busra\\\\OneDrive\\\\Desktop\\\\AlevPenceOtomasyonu\\\\{{ $json['ProjeAdı'] }}\\\\Konular\\\\Konu{{ $json.output.KonuId }}\\\\Slidelar\\\\{{ $json['output.slides'].id }}.txt'",
              "type": "string"
            },
            {
              "id": "c562e2f5-4dd3-48e4-b4a4-7bd536ed3cdf",
              "name": "ImagePath",
              "value": "=C:\\\\Users\\\\busra\\\\OneDrive\\\\Desktop\\\\AlevPenceOtomasyonu\\\\{{ $json['ProjeAdı'] }}\\\\Konular\\\\Konu{{ $json.output.KonuId }}\\\\Görseller\\\\Gorsel{{ $json['output.slides'].id }}.jpg",
              "type": "string"
            },
            {
              "id": "d0d9ac68-feb2-4676-92d5-78d3529da229",
              "name": "output.slides.content",
              "value": "={{ $json['output.slides'].content }}",
              "type": "string"
            },
            {
              "id": "6fde3ee8-9736-4cc6-b45d-5394733ee83d",
              "name": "SlideID",
              "value": "={{ $json['output.slides'].id }}",
              "type": "string"
            },
            {
              "id": "d4fc7b08-7f6f-4a9f-97f3-dbf8c04c3870",
              "name": "ProjeAdı",
              "value": "={{ $json['ProjeAdı'] }}",
              "type": "string"
            },
            {
              "id": "b435fecd-3513-4d5f-a3e5-2f1012a26202",
              "name": "VideoRenk",
              "value": "={{ $json.VideoRenk }}",
              "type": "string"
            },
            {
              "id": "8d94b827-795c-49f4-910e-36d8bdd75aa6",
              "name": "Dosya Yolu",
              "value": "={{ $json['Dosya Yolu'] }}",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": "={{ $json['ProjeAdı'] }}",
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        -64,
        192
      ],
      "id": "bf18f6ce-4b3a-4933-b817-c0067a861968",
      "name": "Veri Düzenleme_Loop 2_Görsel Üretimi ve Metin Kaydı",
      "notesInFlow": true,
      "notes": "Bu Set node’u, 2. workflow’ta her slide item’ı için dosya yollarını ve gerekli alanları tek bir payload’da toplar. Çıktı; slide metnini dosyaya yazma ve arka plan görseli üretme adımlarına hazır, deterministik alanlar içerir.\nGirdi (Split Out sonrası her item)\noutput (obj): KonuId, slides[] (şu item: output.slides)\noutput.slides.id (string): ör. Slide3\noutput.slides.content (string): slide için üretilmiş metin\nProjeAdı (string): proje klasör adı\nNot: Bu şema, 1. workflow’tan gelen payload’ın output.slides altında tutulduğu sürümü baz alır.\nYaptığı İşlem (Alanlar)\noutput (object) → Mevcut output objesini üst seviyeye taşır (değiştirmez).\nSlidePath (string) → Slide metnini kaydetmek için .txt hedefi:\nC:\\Users\\busra\\OneDrive\\Desktop\\AlevPenceOtomasyonu\\{ProjeAdı}\\Konular\\Konu{KonuId}\\Slidelar\\{SlideId}.txt\nImagePath (string) → Arka plan görseli için .jpg hedefi:\nC:\\Users\\busra\\OneDrive\\Desktop\\AlevPenceOtomasyonu\\{ProjeAdı}\\Konular\\Konu{KonuId}\\Görseller\\Gorsel{SlideId}.jpg\noutput.slides.content (string) → Aktif slide’ın metnini üst payload’da erişilebilir kılar.\nSlideID (string) → Örn. Slide3\nProjeAdı (string) → Yolda ve sonraki adımlarda kullanılır.\nÖrnek Çıktı\n{\n  \"output\": { \"KonuId\": 1, \"slides\": { \"id\": \"Slide3\", \"content\": \"...\" } },\n  \"SlidePath\": \"C:\\\\Users\\\\busra\\\\OneDrive\\\\Desktop\\\\AlevPenceOtomasyonu\\\\DepremEgitimi\\\\Konular\\\\Konu1\\\\Slidelar\\\\Slide3.txt\",\n  \"ImagePath\": \"C:\\\\Users\\\\busra\\\\OneDrive\\\\Desktop\\\\AlevPenceOtomasyonu\\\\DepremEgitimi\\\\Konular\\\\Konu1\\\\Görseller\\\\GorselSlide3.jpg\",\n  \"output\": { \"slides\": { \"content\": \"...\" } },\n  \"SlideID\": \"Slide3\",\n  \"ProjeAdı\": \"DepremEgitimi\"\n}"
    },
    {
      "parameters": {
        "command": "=powershell -Command \"$content = \\\"{{ $('Loop Over Items1').item.json['output.slides'].content.replaceAll('\\n', '`n').replace(/ç/g, 'c').replace(/Ç/g, 'C').replace(/ğ/g, 'g').replace(/Ğ/g, 'G').replace(/ı/g, 'i').replace(/I/g, 'I').replace(/ö/g, 'o').replace(/Ö/g, 'O').replace(/ş/g, 's').replace(/Ş/g, 'S').replace(/ü/g, 'u').replace(/Ü/g, 'U') }}\\\"; $path = {{ $json.SlidePath }}; if ($PSVersionTable.PSVersion.Major -ge 7) { Set-Content -LiteralPath $path -Value $content -Encoding utf8NoBOM -NoNewline } else { $enc = New-Object System.Text.UTF8Encoding($false); [System.IO.File]::WriteAllText($path, $content, $enc) }\""
      },
      "type": "n8n-nodes-base.executeCommand",
      "typeVersion": 1,
      "position": [
        112,
        192
      ],
      "id": "d9b2d066-79a4-4346-bc2f-ef684e3e3764",
      "name": "Slide Metinlerini Kaydetme_Loop 2_Görsel Üretimi ve Metin Kaydı",
      "notes": "Bu Execute Command node’u, her slide’ın content metnini PowerShell ile UTF‑8 (BOM’suz) olarak SlidePath’e yazar. Metin içindeki satır sonları Windows uyumlu olacak şekilde dönüştürülür ve Türkçe karakterler (ç, ğ, ı, ö, ş, ü) ASCII eşdeğerlerine çevrilir.\nGirdi\n$json['output.slides'].content → Yazılacak metin (slide içeriği)\n$json.SlidePath → Hedef dosya yolu (örn. …\\Konu1\\Slidelar\\Slide3.txt)\nNode, Loop Over Items1 akışı içinde çalıştığı varsayımıyla, her slide item’ı için ayrı ayrı tetiklenir.\nYaptığı İşlem (Adım adım)\nİçerik Hazırlama:\n\\n satır sonları PowerShell’le uyumlu backtick \\``n’e çevrilir.\nTürkçe karakterler ASCII’ye normalize edilir: ç→c, ğ→g, ı→i, ö→o, ş→s, ü→u (büyük harf karşılıkları dahil).\nYol Ayarı:\nSlidePath değişkenine hedef dosya yolu atanır.\nYazma Operasyonu (UTF‑8, BOM’suz):\nPowerShell 7+: Set-Content -Encoding utf8NoBOM -NoNewline\nPowerShell 5.x: .NET üzerinden WriteAllText ve new UTF8Encoding(false) ile BOM’suz yazım.\nÇıktı\nDiske yazılmış .txt dosyası (slide metni).\nNode’un stdout/stderr çıktıları log amaçlı kullanılabilir."
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=content: {{ $('Veri Düzenleme_Loop 2_Görsel Üretimi ve Metin Kaydı').item.json.output.slides.content }}\nVideoRenk: {{ $('Veri Düzenleme_Loop 2_Görsel Üretimi ve Metin Kaydı').item.json.VideoRenk }}",
        "options": {
          "systemMessage": "You are an experienced visual design expert and prompt engineer.  \nInput:  \n  • content (string): the video’s main message to display in the foreground  \n  • VideoRenk (string): the primary color code to integrate into the background palette  \n\nTask:  \n  • Produce exactly one detailed image-generation prompt (string) describing a background illustration that visually supports the given content.  \n\nRequirements:  \n  1. Focus solely on generating a background scene—do not repeat or paraphrase the content text itself.  \n  2. Include style, composition, color palette, lighting, perspective, and key visual elements that reinforce the content’s theme.  \n  3. Always incorporate the provided VideoRenk into the color palette, ensuring it subtly harmonizes with the entire scene.  \n  4. Ensure the scene feels cohesive and professional, suitable as a subtle, non-distracting video backdrop.  \n  5. Write fluently, without any grammar or spelling errors.  \n  6. Output only the prompt string—no additional JSON, labels, or commentary.  \n  7. Your output must be less than 1000 characters.\n"
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 2.1,
      "position": [
        288,
        192
      ],
      "id": "7ccc77ec-08b4-495f-b3ba-48c4c82f4150",
      "name": "Görsel Prompt Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı",
      "notesInFlow": true,
      "notes": "Bu Görsel Prompt Üretimi_Loop 2 node’u, her bir slide için arka plan görseli üretmek üzere AI’ye tek satırlık, detaylı ve hedefe yönelik bir image generation prompt hazırlatıyor.\nGörevi\nGirdi: content → Slide’ın ön planda gösterilecek metni (yani izleyiciye iletilmek istenen mesaj).\nÇıktı: Yalnızca arka plan sahnesini tanımlayan, profesyonel, akıcı ve < 1000 karakterlik tek bir prompt string.\nKurallar\nYalnızca arka plan sahnesi tarif edilir — content’teki metin tekrarlanmaz veya yeniden yazılmaz.\nStil, kompozisyon, renk paleti, ışık, perspektif ve konuyla uyumlu görsel öğeler net şekilde belirtilir.\nGörsel profesyonel görünmeli ve ön plandaki yazıyı boğmayacak şekilde sakin bir arka plan olmalı.\nÇıktı yalnızca metin olur, JSON veya ek etiket eklenmez.\nHatalı dilbilgisi veya imla hatası olmamalı.\nTek bir prompt üretilir, uzunluğu 1000 karakteri geçmez."
    },
    {
      "parameters": {
        "resource": "image",
        "prompt": "={{ $json.output.substring(0, 999) }}",
        "options": {},
        "requestOptions": {}
      },
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [
        624,
        192
      ],
      "id": "e04b45fd-c783-4d23-84ba-54649c4ddbbc",
      "name": "Görsel Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı",
      "credentials": {
        "openAiApi": {
          "id": "X3YytVjo408i6jnV",
          "name": "OpenAi account"
        }
      },
      "notes": "Bu OpenAI (Image) node’u, bir önceki adımda üretilen tek satırlık arka plan sahnesi prompt’unu kullanarak arka plan görselini üretir. Prompt, güvenlik için substring(0, 999) ile kısaltılır. Çıktı binary imaj olup sonraki adımda ImagePath’e yazılmaya hazırdır.\nGirdi\nPrompt: ={{ $json.output.substring(0, 999) }}\nBurada $json.output’un salt string (prompt) olduğundan emin olun. Eğer “Görsel Prompt Üretimi” node’u çıktıyı item.json altındaki farklı bir alana yazıyorsa (örn. item.json.prompt), bu ifadeyi aynıyla güncelleyin.\nYaptığı İşlem\nOpenAI’nin görsel üretim servisine tek bir metin prompt’u gönderir.\nVarsayılan ayarlarla 1 adet görsel üretir (model/size/options belirtmediğiniz için node varsayılanlarını kullanır).\nÇıktı\nBinary: Üretilen görsel (genelde data veya image isimli binary property).\nJSON: Modele göre url veya meta alanları gelebilir (node konfigürasyonuna bağlı).\nBu binary içerik, bir sonraki adımda Write File / Move Binary Data ile\nImagePath’e kaydedilerek FFmpeg hattına aktarılır.\nSüreçteki Yeri\nGörsel Prompt Üretimi_Loop 2 → arka plan sahnesi prompt (string)\nBu node → prompt’tan görüntü üretir (binary)\nWrite File → ImagePath’e .jpg/.png olarak kaydet\nFFmpeg → slide süresi (SaniyeBundle) ile montaj"
    },
    {
      "parameters": {
        "operation": "write",
        "fileName": "={{ $('Veri Düzenleme_Loop 2_Görsel Üretimi ve Metin Kaydı').item.json.ImagePath }}",
        "options": {}
      },
      "type": "n8n-nodes-base.readWriteFile",
      "typeVersion": 1,
      "position": [
        640,
        384
      ],
      "id": "07e1c191-2fbd-4089-a937-0ec38d85112f",
      "name": "Görseli Lokalde Kaydetme_Loop 2_Görsel Üretimi ve Metin Kaydı"
    },
    {
      "parameters": {
        "jsCode": "// === KAYNAK ===\nconst item      = $('Veri Ayrıştırma_Bölümleme').first().json; // Split Out sonrası tek item\nconst rootAll   = $('Veri Ayrıştırma_Bölümleme').first().json;                // Tam payload (slides burada)\nconst konuId    = item.KonuId;\nconst slideCount= item.SlideCount;\nconst saniyeBundleOriginal = item.SaniyeBundle.slice();\nconst projeAdi  = item.ProjeAdı;\nconst rootPath  = item['Dosya Yolu'];\nconst rawBoyut  = (item.Boyut ?? \"\").toString().trim();\nconst fitMode   = (item.FitMode || \"contain\").toString().trim().toLowerCase();\n\n// === BOYUT/FORMAT SEÇİMİ ===\nfunction pickPreset(s){\n  if(!s) return \"16:9\";\n  const t = s.toLowerCase().replace(/\\s+/g,\"\");\n  const mRatio = t.match(/^(\\d+)\\s*[:x]\\s*(\\d+)$/);\n  if (mRatio){ const rw=+mRatio[1], rh=+mRatio[2]; if(rw>0&&rh>0){\n    const r=rw/rh;\n    if (Math.abs(r-16/9)<0.01) return \"16:9\";\n    if (Math.abs(r-9/16)<0.01) return \"9:16\";\n    if (Math.abs(r-1   )<0.01) return \"1:1\";\n    return r>1 ? \"16:9\" : \"9:16\";\n  }}\n  const mRes = t.match(/^(\\d+)\\s*x\\s*(\\d+)$/);\n  if (mRes){ const W=+mRes[1], H=+mRes[2]; if(W>0&&H>0){\n    const r=W/H;\n    if (Math.abs(r-16/9)<0.01) return \"16:9\";\n    if (Math.abs(r-9/16)<0.01) return \"9:16\";\n    if (W===H)                 return \"1:1\";\n    return r>1 ? \"16:9\" : \"9:16\";\n  }}\n  if (/^(youtube|landscape)$/.test(t)) return \"16:9\";\n  if (/^(reels|story|tiktok|portrait|dikey)$/.test(t)) return \"9:16\";\n  if (/^(square|kare)$/.test(t)) return \"1:1\";\n  return \"16:9\";\n}\nconst videoFormat = pickPreset(rawBoyut);\n\n// === ÇÖZÜNÜRLÜK ===\nlet targetW, targetH;\nswitch (videoFormat) {\n  case \"9:16\": targetW=1080; targetH=1920; break;\n  case \"1:1\":  targetW=1080; targetH=1080; break;\n  case \"16:9\":\n  default:     targetW=1920; targetH=1080; break;\n}\nconst isPortrait = (videoFormat === \"9:16\");\n\n// === GÜVENLİ ALAN & GÖRSEL PARAM ===\nconst safeMarginH = Math.round(targetW * (isPortrait ? 0.10 : 0.08));\nconst safeMarginV = Math.round(targetH * (isPortrait ? 0.14 : 0.10));\nconst safeW = targetW - 2*safeMarginH;\nconst safeH = targetH - 2*safeMarginV;\n\nconst lineSpaceFactorBase = isPortrait ? 0.10 : 0.12;   // satır aralığı faktörü\nconst shadow    = Math.max(2, Math.round(targetH * 0.004));\nconst boxBorder = Math.max(20, Math.round(targetH * (isPortrait ? 0.018 : 0.020)));\n\nconst base      = `${rootPath}\\\\${projeAdi}\\\\Konular`;\nconst konuPath  = `${base}\\\\Konu${konuId}`;\nconst imgDir    = `${konuPath}\\\\Görseller`;\nconst textDir   = `${konuPath}\\\\Slidelar`;              // TXT'ler\nconst audioPath = `${konuPath}\\\\Ses${konuId}.mp3`;\nconst outputPath= `${rootPath}\\\\${projeAdi}\\\\VideoBölümler\\\\output${konuId}.mp4`;\n\nfunction escPath(p){ return p.replace(/\\\\/g,\"/\").replace(/:/,\"\\\\:\"); }\nconst fontFileEscaped = \"C\\\\:/Windows/Fonts/calibrib.ttf\";\n\n// === SÜRE ===\nconst fadeSec = 1;\nconst audioDurationSec = 51.54; // istersen ffprobe ile dinamik\nconst saniyeBundle = saniyeBundleOriginal.slice();\nconst totalSlidesDur = saniyeBundle.reduce((a,b)=>a+b,0);\nconst baseVideoDur   = totalSlidesDur - (slideCount - 1) * fadeSec;\nconst extraTail      = Math.max(0, audioDurationSec - baseVideoDur);\nsaniyeBundle[slideCount - 1] += extraTail;\n\n// === GÖRSEL INPUT ===\nconst imageInputs=[];\nfor(let i=1;i<=slideCount;i++){\n  const dur = saniyeBundle[i-1];\n  const imgPath = `${imgDir}\\\\GorselSlide${i}.jpg`;\n  imageInputs.push(`-loop 1 -t ${dur} -i \"${imgPath}\"`);\n}\n\n// === FIT MOD ===\n// 16:9'da her zaman cover uygula (tam doldur, kırpılabilir). 9:16 / 1:1 FitMode'a bağlı.\nlet fitFilter;\nif (videoFormat === \"16:9\") {\n  fitFilter = `scale=${targetW}:${targetH}:force_original_aspect_ratio=increase,crop=${targetW}:${targetH}`;\n} else {\n  fitFilter = (fitMode === \"cover\")\n    ? `scale=${targetW}:${targetH}:force_original_aspect_ratio=increase,crop=${targetW}:${targetH}`\n    : `scale=${targetW}:${targetH}:force_original_aspect_ratio=decrease,pad=${targetW}:${targetH}:(ow-iw)/2:(oh-ih)/2`;\n}\n\n// === SLIDE LİSTESİ ===\nconst slides = (rootAll?.output && Array.isArray(rootAll.output.slides))\n  ? rootAll.output.slides\n  : (Array.isArray(item.output?.slides) ? item.output.slides : []);\n\n// TXT yolu (SlideID bazlı)\nfunction slideTxtPath(i){\n  const slideId = slides[i-1]?.id || `Slide${i}`;\n  return `${textDir}\\\\${slideId}.txt`;\n}\n\n// İçerik istatistiği (satır sayısı & en uzun satır) — güvenli\nfunction getContentStats(i){\n  const raw = (slides[i-1]?.content ?? \"\")\n    .replace(/\\r\\n/g, \"\\n\")\n    .replace(/`n/g, \"\\n\")\n    .trim();\n\n  let linesArr = raw.split(\"\\n\");\n  const hasAnyText = linesArr.some(s => s.trim().length > 0);\n  if (!hasAnyText) {\n    linesArr = [\" \"];\n  } else {\n    linesArr = linesArr.filter(s => s.trim().length > 0);\n  }\n\n  let maxLen = 0;\n  for (const L of linesArr) {\n    const widen = (L.match(/[WM@%ŞĞÜÖÇİw]/g) || []).length;\n    const len = L.length + Math.floor(widen * 0.3);\n    if (len > maxLen) maxLen = len;\n  }\n\n  return { lineCount: Math.max(1, linesArr.length), longest: Math.max(1, maxLen) };\n}\n\n// Dinamik font çözümü (güvenli alana sığdır)\nfunction solveFontSize(i){\n  const { lineCount, longest } = getContentStats(i);\n  const kAvgChar = isPortrait ? 0.68 : 0.64;       // avg char width ≈ k * fs\n  const lsFactor = lineSpaceFactorBase;\n\n  const fsW = Math.floor(safeW / (longest * kAvgChar));           // genişlik sınırı\n  const fsH = Math.floor(safeH / (lineCount * (1 + lsFactor)));   // yükseklik sınırı\n\n  const fsBase = Math.round(targetH * (isPortrait ? 0.040 : 0.045)); // 9:16 ~%4.0H, 16:9 ~%4.5H\n  let fs = Math.min(fsW, fsH, fsBase);\n  fs = Math.max(18, Math.min(fs, Math.round(targetH * 0.08)));    // 18px ≤ fs ≤ %8H\n  const lineSpacing = Math.max(2, Math.round(fs * lsFactor));\n  return { fs, lineSpacing };\n}\n\n// === FİLTRE BLOKLARI (TXT'den oku; Sadece drawtext box) ===\nconst filterBlocks=[];\nfor(let i=1;i<=slideCount;i++){\n  const idx = i-1;\n  const txtPath = escPath(slideTxtPath(i));\n  const { fs, lineSpacing } = solveFontSize(i);\n\n  const block =\n    `[${idx}:v]` +\n    `${fitFilter},setsar=1,format=yuv420p,` +\n    // Metnin etrafında otomatik kutu (arka zemin — metne göre şekillenir)\n    `drawtext=fontfile='${fontFileEscaped}':` +\n      `textfile='${txtPath}':` +\n      `fontcolor=white:fontsize=${fs}:line_spacing=${lineSpacing}:` +\n      `text_shaping=1:fix_bounds=1:` +\n      `x=${safeMarginH}+(w-${2*safeMarginH}-text_w)/2:` +\n      `y=${safeMarginV}+(h-${2*safeMarginV}-text_h)/2:` +\n      `shadowcolor=black:shadowx=${shadow}:shadowy=${shadow}:` +\n      `box=1:boxcolor=black@0.6:boxborderw=${boxBorder}` +\n    `[v${idx}]`;\n\n  filterBlocks.push(block);\n}\n\n// === GEÇİŞLER ===\nconst transitionBlocks=[];\nlet prevLabel   = `[v0]`;\nlet prevDur     = saniyeBundle[0];\nfor(let i=0;i<slideCount-1;i++){\n  const nextIn   = `[v${i+1}]`;\n  const outLabel = `vt${i}`;\n  const offset   = prevDur - fadeSec;\n  transitionBlocks.push(\n    `${prevLabel}${nextIn}xfade=transition=fade:duration=${fadeSec}:offset=${offset}[${outLabel}]`\n  );\n  prevDur   = prevDur + saniyeBundle[i+1] - fadeSec;\n  prevLabel = `[${outLabel}]`;\n}\nlet videoOutputLabel = `[v${slideCount-1}]`;\nif(transitionBlocks.length>0) videoOutputLabel = `[vt${transitionBlocks.length-1}]`;\n\n// === FİNAL FİLTRE ===\nconst filterComplex =\n  filterBlocks.join(\";\") + \";\" +\n  transitionBlocks.join(\";\") + (transitionBlocks.length?\";\":\"\") +\n  `${videoOutputLabel}scale=${targetW}:${targetH}:flags=bicubic,setsar=1,format=yuv420p[video]`;\n\n// === MAP & CODEC ===\nconst mapLine   = `-map \"[video]\" -map ${slideCount}:a`;\nconst codecLine = `-c:v libx264 -c:a aac -b:a 192k -shortest -pix_fmt yuv420p \"${outputPath}\"`;\n\n// === KOMUT ===\nconst ffmpegCommand =\n  \"ffmpeg \" + imageInputs.join(\" \") + \" \" +\n  `-i \"${audioPath}\" ` +\n  `-filter_complex \"${filterComplex}\" ` +\n  `${mapLine} ${codecLine}`;\n\n// === ÇIKTI ===\nreturn [{\n  json:{\n    ffmpegCommand,\n    extraTailAddedSeconds: extraTail,\n    rootPath,\n    formatUsed: videoFormat,\n    targetResolution: `${targetW}x${targetH}`,\n    fitMode\n  }\n}];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        208,
        -128
      ],
      "id": "15c3903e-fbb0-4e01-908e-a874d2106c4f",
      "name": "FFMPEG Üretken Kod Üreteci_Loop 2 Done_Video Bölüm Üretimi",
      "notesInFlow": true,
      "notes": "Bu Code node’u, 2. workflow’ta her KonuId için FFmpeg’e verilecek tek satırlık komutu üretir.\nKomut; slide görsellerini (süreleri SaniyeBundle), slide metinlerini (Slidelar/*.txt) ve ses dosyasını (Ses{KonuId}.mp3) alıp, 1920×1080 video oluşturacak şekilde filter_complex zincirini kurar.\nGirdi (beklenen alanlar)\nKaynak: $('Veri Ayrıştırma_Bölümleme').first().json\nKonuId (number)\nSlideCount (number)\nSaniyeBundle (number[]) – her slide’ın gösterim süresi (saniye)\nProjeAdı (string) – proje klasör adı\nKlasör yapısı (önceden oluşturulmuş olmalı):\n…/{ProjeAdı}/Konular/Konu{KonuId}/{Görseller, Slidelar} ve …/Ses{KonuId}.mp3, çıktı: …/VideoBölümler/output{KonuId}.mp4\nNe Yapıyor?\nYol Tanımları\nbase/konuPath/imgDir/textDir/audioPath/outputPath oluşturulur (Windows → ffmpeg için / kullanımı).\nfixPath() ile C:\\… → C/… ve C: → C\\: olarak filter_complex içinde güvenli hâle getirilir.\nYazı tipi: C:\\Windows\\Fonts\\calibrib.ttf (Calibri Bold Italic) kaçışlanır → fontFileEscaped.\nGirdi Akışları (inputs)\nHer slide için: -loop 1 -t {dur} -i \"…/GorselSlide{i}.jpg\" eklenir.\nBu sayede her görsel istenen süre kadar akış olarak okunur.\nFiltre Zinciri (filter_complex)\nHer görsel için sırayla:\nscale=1920:1080:force_original_aspect_ratio=increase\ncrop=1920:1080, setsar=1, format=yuv420p\nArka plan yumuşatma: drawbox … color=white@0.3\nMetin bindirme: drawtext fontfile='…calibrib.ttf' textfile='…/Slide{i}.txt' fontcolor=white fontsize=32 x=(w-text_w)/2 y=(h-text_h)/2 shadow … box … line_spacing=4\nHer bloğun çıkışı [v{i-1}]\nTüm [v0][v1]… akışları concat=n={SlideCount}:v=1:a=0 ile tek videoya birleştirilir → [video].\nSes ve Haritalama\nGörsellerden sonra ses input’u eklenir: -i \"…/Ses{KonuId}.mp3\".\n-map \"[video]\" -map {SlideCount}:a → ses akışı, eklenen son input (indeks = slide sayısı) olarak alınır.\nKodlayıcı ve çıktı\n-c:v libx264 -c:a aac -b:a 192k -shortest \"…/output{KonuId}.mp4\"\nTek Satır Komut\nTüm parçalar ffmpegCommand alanında tek satır olarak döndürülür.\nÇıktı\n{\n  \"ffmpegCommand\": \"ffmpeg -loop 1 -t 3.5 -i \\\".../GorselSlide1.jpg\\\" ... -i \\\".../Ses1.mp3\\\" -filter_complex \\\"[0:v]...drawtext... [v0];[1:v]... [v1];... [v0][v1]concat=n=2:v=1:a=0,format=yuv420p[video]\\\" -map \\\"[video]\\\" -map 2:a -c:v libx264 -c:a aac -b:a 192k -shortest \\\".../output1.mp4\\\"\"\n}"
    },
    {
      "parameters": {
        "command": "={{ $json.ffmpegCommand }}"
      },
      "type": "n8n-nodes-base.executeCommand",
      "typeVersion": 1,
      "position": [
        432,
        -128
      ],
      "id": "197c4f49-05dc-43f0-a8c6-e5797df7f018",
      "name": "Bölümü Oluştur_Loop 2 Done_Video Bölüm Üretimi",
      "notes": "Bu Bölümü Oluştur node’u aslında bir önceki node’un (FFmpeg Komut Derleyici – Code1) çıktısını çalıştırma görevini üstleniyor.\nNe yapıyor?\nGirdi: Code1 node’undan gelen ffmpegCommand alanındaki tek satırlık FFmpeg komutu.\nİşlem: Execute Command tipi olduğu için bu komutu sunucuda/yerel ortamda işletim sisteminin komut satırında çalıştırır.\nSonuç: FFmpeg, slayt görselleri + metin bindirmeleri + ses dosyasını alarak ilgili KonuId’ye ait video bölümünü (output{KonuId}.mp4) üretir.\nNeden önemli?\nRender sürecinin son adımı: Tüm veri hazırlama, dosya yollarını belirleme, süre hesaplama işlemleri tamamlandıktan sonra video dosyası burada fiziksel olarak üretilir."
    }
  ],
  "connections": {
    "OpenAI Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "Görsel Prompt Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Loop Over Items1": {
      "main": [
        [
          {
            "node": "FFMPEG Üretken Kod Üreteci_Loop 2 Done_Video Bölüm Üretimi",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Veri Düzenleme_Loop 2_Görsel Üretimi ve Metin Kaydı",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Bölümlemeyi Başlat": {
      "main": [
        [
          {
            "node": "Veri Ayrıştırma_Bölümleme",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Veri Ayrıştırma_Bölümleme": {
      "main": [
        [
          {
            "node": "Loop Over Items1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Veri Düzenleme_Loop 2_Görsel Üretimi ve Metin Kaydı": {
      "main": [
        [
          {
            "node": "Slide Metinlerini Kaydetme_Loop 2_Görsel Üretimi ve Metin Kaydı",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Slide Metinlerini Kaydetme_Loop 2_Görsel Üretimi ve Metin Kaydı": {
      "main": [
        [
          {
            "node": "Görsel Prompt Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Görsel Prompt Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı": {
      "main": [
        [
          {
            "node": "Görsel Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Görsel Üretimi_Loop 2_Görsel Üretimi ve Metin Kaydı": {
      "main": [
        [
          {
            "node": "Görseli Lokalde Kaydetme_Loop 2_Görsel Üretimi ve Metin Kaydı",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Görseli Lokalde Kaydetme_Loop 2_Görsel Üretimi ve Metin Kaydı": {
      "main": [
        [
          {
            "node": "Loop Over Items1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "FFMPEG Üretken Kod Üreteci_Loop 2 Done_Video Bölüm Üretimi": {
      "main": [
        [
          {
            "node": "Bölümü Oluştur_Loop 2 Done_Video Bölüm Üretimi",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "instanceId": "f5a0320ab21127a856688bc4da9126b2bd4265d00501bd01be991d1367ba6f99"
  }
}
