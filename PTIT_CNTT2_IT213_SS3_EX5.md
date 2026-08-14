# Bai 5: Do loi & Dong goi - Co che tu sua loi (Error Feedback Loop)

## 1. Ma nguon Java hoan chinh cho SelfHealingExtractionService

```java
package com.rikkei.ai.service;

import com.rikkei.hr.dto.CandidateExtraction;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.Collections;

@Service
public class SelfHealingExtractionService {

    private static final Logger log = LoggerFactory.getLogger(SelfHealingExtractionService.class);

    private final ChatModel chatModel;
    private final BeanOutputConverter<CandidateExtraction> converter;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
        this.converter = new BeanOutputConverter<>(CandidateExtraction.class);
    }

    public CandidateExtraction extractWithRetry(String rawText, int maxRetries) {
        String basePrompt = """
            Ban la he thong trich xuat du lieu tu van ban sang JSON.
            Noi dung can trich xuat:
            \"\"\"%s\"\"\"
            
            %s
            """;

        String currentPrompt = String.format(basePrompt, rawText, converter.getFormatInstructions());
        String lastError = null;

        for (int attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                log.info("Thuc hien trich xuat lan thu: {}/{}", attempt, maxRetries);

                // Neu day la lan retry do loi, bo sung thong diep loi vao prompt
                if (lastError != null) {
                    currentPrompt = String.format("""
                        Ban la he thong trich xuat du lieu tu van ban sang JSON.
                        Noi dung can trich xuat:
                        \"\"\"%s\"\"\"
                        
                        [CANH BAO SUA LOI]
                        O lan tra ve truoc, ket qua cua ban da gay loi phan tich JSON voi thong diep sau:
                        \"%s\"
                        Hay sua lai toan bo chuoi JSON, dam bao hop le tuyet doi va khong co loi tren.
                        
                        %s
                        """, rawText, lastError, converter.getFormatInstructions());
                }

                // Goi mo hinh AI
                String aiResponse = chatModel.call(new Prompt(currentPrompt))
                        .getResult()
                        .getOutput()
                        .getText();

                // Tien hanh parse JSON sang Record
                return converter.convert(aiResponse);

            } catch (Exception ex) {
                lastError = ex.getMessage();
                log.warn("Lan {} that bai khi chuyen doi ket qua LLM. Loi: {}", attempt, lastError);
            }
        }

        // Vuot qua so lan retry: Tra ve fallback record mac dinh
        log.error("Vuot qua {} lan retry. Tra ve ban ghi fallback mac dinh.", maxRetries);
        return createFallbackRecord();
    }

    private CandidateExtraction createFallbackRecord() {
        return new CandidateExtraction(
                "UNKNOWN",
                "",
                "unknown@domain.com",
                Collections.emptyList(),
                0
        );
    }
}
```

---

## 2. Phan tich Trade-off ve Latency, Chi phi Token va Do tin cay

### 1. Do tin cay cua he thong (System Reliability)
- Uu diem:
  - Nang cao ty le thanh cong tong the (Success Rate) cua quy trinh ETL len tren 98%, dac biet khi su dung cac mo hinh LLM nho hoac cuc bo (nhu Qwen 7B, Llama 8B) von de mac loi format.
  - He thong khong bi crash hay tra ve HTTP 500 khi gap loi phan tich Jackson.
  - Cung cap che do du phong (Fallback record) giup quy trinh nghiep vu phia sau van tiep tuc hoat dong ma khong bi dung dot ngot.

### 2. Do tre phan hoi (Latency)
- Nhuoc diem:
  - Do tre tang tuyen tinh theo so lan thu lai. Moi lan goi LLM ton tu 2 den 10 giay, neu retry 3 lan thi tong do tre co the len toi 10 - 30 giay cho mot request.
- Giai phap toi uu:
  - Gioi han `maxRetries` o muc hop ly (thuong la 2 hoac 3 lan).
  - Chuyen cac tac vu ETL nang thanh xu ly bat dong bo (Asynchronous Background Job qua Message Queue nhu Kafka/RabbitMQ) thay vi xu ly dong bo truc tiep tren HTTP request cua nguoi dung.

### 3. Chi phi Token (Token Cost)
- Nhuoc diem:
  - Moi lan retry se phai gui lai toan bo noi dung van ban goc, kem them thong tin loi chi tiet va schema dinh dang.
  - Luong input token va output token bi nhan len theo so lan thu lai, lam tang chi phi su dung API neu dung cac cloud model (OpenAI, Anthropic).
- Giai phap toi uu:
  - Chi trich loc doan ngan cua thong diep loi (Stacktrace ngan gon) thay vi truyen toan bo log he thong.
  - Ket hop Prompt Engineering chat che ngay tu lan goi dau tien de giam toi da ty le phai retry.
