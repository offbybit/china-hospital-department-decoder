# China Hospital Department (科室) Bilingual Taxonomy & Triage Reference

Open-access English-to-Chinese dataset mapping **24 core clinical specialties** used in mainland China's Grade-3A (*三甲*) public hospitals — including exact Hanzi (`科室`), Pinyin pronunciation, common symptom triggers, and **Medical (`内科`) vs. Surgical (`外科`)** booking traps.

- **Interactive Web Decoder (Search + One-Click Copy):** [https://sinomedguide.com/guides/symptom-to-chinese-hospital-department-decoder/](https://sinomedguide.com/guides/symptom-to-chinese-hospital-department-decoder/)
- **1-Page Printable Bilingual Emergency Card (A4 PDF):** [https://sinomedguide.com/downloads/china-medical-emergency-card-bilingual.pdf](https://sinomedguide.com/downloads/china-medical-emergency-card-bilingual.pdf)
- **Top 26 Verified Grade-3A Hospital IMC Directories:** [https://sinomedguide.com/hospitals/](https://sinomedguide.com/hospitals/)
- **Related Open Dataset (Zenodo DOI):** [Cross-National Western vs. China Medical Wait-Time Benchmark (`10.5281/zenodo.24748882`)](https://doi.org/10.5281/zenodo.24748882)

---

## Why This Dataset Exists

Unlike the UK, Canada, Australia, or the US, mainland China's public teaching hospitals have **no family doctor (GP/PCP) gatekeeper**. Foreign visitors, expats, and study-abroad students must choose the exact sub-specialty department (`科室`, *kēshì*) themselves in WeChat/Alipay hospital mini-programs or at the registration desk.

Two mistakes cause most wrong-clinic registrations:
1. **Confusing `内科` (Medical / Non-Surgical) vs. `外科` (Surgical):** e.g., booking Medical Neurology (`神经内科`) for a brain tumor or herniated disc that requires Neurosurgery (`神经外科`) or Spine Surgery (`脊柱外科`), or booking Nephrology (`肾内科`) for kidney stones that belong to Urology (`泌尿外科`).
2. **Booking a Health Checkup Center (`体检中心`) for active symptoms:** Checkup centers only run fixed preventive screening packages and do not diagnose active symptoms or prescribe treatment.

> **Emergency Notice:** For life-threatening emergencies in mainland China (chest pain, stroke signs, major trauma, anaphylaxis), dial **120** or go directly to **急诊科 (Emergency Room)**.

---

## Files Included

| File | Format | Description |
| :--- | :--- | :--- |
| [`data/departments.json`](./data/departments.json) | JSON | Full structured taxonomy (24 departments, symptoms, booking traps, canonical & hospital URLs) |
| [`data/departments.csv`](./data/departments.csv) | CSV (UTF-8) | Flat RFC-4180 table ready for spreadsheets, pandas, Anki flashcards, or localization pipelines |

### Quick Usage Example (Python)

```python
import json

with open("data/departments.json", encoding="utf-8") as f:
    db = json.load(f)

for dept in db["departments"]:
    if "kidney stone" in " ".join(dept["common_symptoms"]).lower():
        print(dept["english_name"], "->", dept["chinese_hanzi"], f"({dept['pinyin']})")
        print("Trap:", dept["booking_trap"])
```

---

## 24-Department Quick Reference Table

| # | English Specialty | Chinese Name (科室) | Pinyin | Key Symptoms / Use Case |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **IMC General Internal Medicine / Multi-Disciplinary Team (MDT)** | `国际医疗部全科 / 多学科联合门诊 (MDT)` | Guójì Yīliáobù Quánkē / MDT | Multiple unexplained symptoms; Don’t know which specialist to see |
| 2 | **Medical Oncology** | `肿瘤内科` | Zhǒngliú Nèikē | Solid tumor staging & treatment plan; Chemotherapy / targeted therapy / immunotherapy |
| 3 | **Hematology (Blood Cancers & CAR-T)** | `血液科` | Xuèyèkē | Leukemia / lymphoma / multiple myeloma; CAR-T cell therapy evaluation |
| 4 | **Radiation Oncology & Proton/Heavy-Ion Therapy** | `放疗科` | Fàngliáokē | Proton or carbon-ion particle therapy; Stereotactic radiosurgery (SBRT / CyberKnife) |
| 5 | **Neurosurgery** | `神经外科` | Shénjīng Wàikē | Brain tumor (glioma, meningioma, pituitary); Brain aneurysm or AVM |
| 6 | **Neurology (Medical)** | `神经内科` | Shénjīng Nèikē | Migraine / chronic headache; Seizures / epilepsy |
| 7 | **Orthopedics, Spine & Sports Medicine** | `骨科 / 脊柱外科 / 运动医学科` | Gǔkē / Jǐzhù Wàikē / Yùndòng Yīxuékē | Herniated disc / sciatica / back pain; ACL tear / meniscus / shoulder rotator cuff |
| 8 | **Pain Medicine & Rehabilitation** | `疼痛科 / 康复医学科` | Téngtòngkē / Kāngfù Yīxuékē | Chronic nerve pain / post-shingles neuralgia; Non-surgical back or neck pain blocks |
| 9 | **Cardiology (Medical & Interventional)** | `心内科` | Xīnnèikē | Chest tightness / angina / coronary CTA; Atrial fibrillation (AFib) / palpitations |
| 10 | **Cardiac Surgery & Thoracic (Lung) Surgery** | `心外科 / 胸外科` | Xīnwàikē / Xiōngwàikē | Heart valve repair / replacement / bypass (CABG); Adult or pediatric congenital heart defects |
| 11 | **Respiratory & Pulmonary Medicine** | `呼吸与危重症医学科` | Hūxī yǔ Wēizhòngzhèng Yīxuékē | Persistent cough (>3 weeks) / shortness of breath; Asthma / COPD / pulmonary fibrosis |
| 12 | **Vascular Surgery** | `血管外科` | Xuèguǎn Wàikē | Abdominal aortic aneurysm (AAA); Deep vein thrombosis (DVT) / swollen leg |
| 13 | **Gastroenterology (Endoscopy & GI Medicine)** | `消化内科` | Xiāohuà Nèikē | Sedated gastroscopy & colonoscopy (无痛胃肠镜); Chronic reflux (GERD) / H. pylori / stomach pain |
| 14 | **Hepatobiliary & General GI Surgery** | `肝胆外科 / 胃肠外科 / 普外科` | Gāndǎn Wàikē / Wèicháng Wàikē / Pǔwàikē | Gallstones / gallbladder polyps; Liver tumor / pancreatic mass / hernia |
| 15 | **Urology (Surgical Urinary & Prostate)** | `泌尿外科` | Mìniào Wàikē | Kidney stones / ureteral stones; Enlarged prostate (BPH) / elevated PSA / prostate cancer |
| 16 | **Nephrology (Medical Kidney)** | `肾内科` | Shènnèikē | Elevated creatinine / low eGFR / CKD; Protein or foam in urine (proteinuria) |
| 17 | **Ophthalmology (Eye Care)** | `眼科` | Yǎnkē | Retinal detachment / macular degeneration; Cataracts / glaucoma / high eye pressure |
| 18 | **ENT / Otorhinolaryngology (Ear, Nose & Throat)** | `耳鼻咽喉头颈外科` | Ěrbí Yānhóu Tóujǐng Wàikē | Sudden hearing loss / tinnitus / ear infection; Chronic sinusitis / nasal polyps / deviated septum |
| 19 | **Stomatology (Dental & Oral-Maxillofacial Surgery)** | `口腔科 / 口腔颌面外科` | Kǒuqiāngkē / Kǒuqiāng Hémiàn Wàikē | Dental implants / crowns / root canal; Impacted wisdom teeth / jaw cysts |
| 20 | **Dermatology & Reconstructive Plastic Surgery** | `皮肤科 / 整形外科` | Pífūkē / Zhěngxíng Wàikē | Eczema / psoriasis / severe acne / hives; Suspicious mole / skin biopsy (dermoscopy) |
| 21 | **Pediatrics & Pediatric Surgery** | `儿科 / 小儿外科` | Érkē / Xiǎo’ér Wàikē | Childhood rare diseases / congenital heart; Pediatric oncology / hematology / epilepsy |
| 22 | **Gynecology & Obstetrics (OB/GYN)** | `妇科 / 产科` | Fùkē / Chǎnkē | Uterine fibroids / ovarian cysts / endometriosis; Abnormal bleeding / HPV / cervical screening |
| 23 | **Endocrinology, Rheumatology & Allergy** | `内分泌科 / 风湿免疫科 / 变态反应科` | Nèifēnmìkē / Fēngshī Miǎnyìkē / Biàntài Fǎnyìngkē | Thyroid hormone imbalance / diabetes / PCOS (内分泌科); Lupus / rheumatoid arthritis / Sjögren’s / vasculitis (风湿免疫科) |
| 24 | **Psychiatry & Clinical Psychology** | `精神科 / 心理医学科` | Jīngshénkē / Xīnlǐ Yīxuékē | Depression / anxiety / panic disorder; Chronic insomnia / sleep disorders |

---

## License & Attribution

Released under **Creative Commons Attribution 4.0 International (CC-BY 4.0)**. Developers, translators, university study-abroad offices, and researchers are free to reuse or build apps on this taxonomy with attribution to **SinoMedGuide** ([https://sinomedguide.com](https://sinomedguide.com)).

**Disclaimer:** Administrative and linguistic navigation aid only — not medical advice or clinical triage. Corrections or pull requests welcome via GitHub Issues or `editorial@sinomedguide.com`.
