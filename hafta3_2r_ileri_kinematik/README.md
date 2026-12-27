# Hafta 3 — 2R Düzlemsel Robot Kol İleri Kinematiği ve Poz Görselleştirmesi

**Proje:** Simulation-Based Performance Evaluation of Robotic AI Models  
**Öğrenci:** Elif Pesen (GTÜ Matematik — İŞKUR Gençlik Programı)  
**Danışman:** Dr. Salih Sarp  
**Yol Haritası Aşaması:** Hafta 3 — Robot Geometry (2R Planar Arm Forward Kinematics)

## Amaç

Bu çalışmada iki eklemli düzlemsel robot kol (*2R planar open chain*) için ileri kinematik (*forward kinematics*) denklemleri hem doğrudan geometrik yöntemle hem de $SE(2)$ homojen dönüşüm matrisi çarpımıyla türetilmiş, sayısal tutarlılık testleriyle doğrulanmış ve çoklu pozlar, çalışma alanı (*workspace*) ile yörünge taramaları görselleştirilmiştir.

## Matematiksel Model

Bağ uzunlukları $l_1 = 1.0\text{ m}$, $l_2 = 0.6\text{ m}$ ve eklem açıları $q_1, q_2 \in (-\pi, \pi]$ olmak üzere:

- **Dirsek noktası:** $P_1 = (l_1 \cos q_1,\; l_1 \sin q_1)$
- **Uç işlevci:** $x = l_1 \cos q_1 + l_2 \cos(q_1 + q_2)$, $y = l_1 \sin q_1 + l_2 \sin(q_1 + q_2)$, $\phi = q_1 + q_2$
- **$SE(2)$ matris formu:** ${}^0T_2 = \operatorname{Rot}(q_1)\operatorname{Trans}_x(l_1)\operatorname{Rot}(q_2)\operatorname{Trans}_x(l_2)$
- **Çalışma alanı:** $0.4\text{ m} \le \sqrt{x^2 + y^2} \le 1.6\text{ m}$ (halka alanı $\approx 7.5398\text{ m}^2$)

## Dosyalar

- `hafta3_2r_ileri_kinematik_ve_gorsellestirme.ipynb` — 3 parçalı Google Colab defteri
- `requirements.txt` — Python paket bağımlılıkları
- `fig1_coklu_pozlar.png` — 6 farklı poz ve uç işlevci yerel eksen vektörleri
- `fig2_calisma_alani_ve_elbow.png` — 20.000 örnekli çalışma alanı ve çift konfigürasyon örneği
- `fig3_eklem_yorungesi_ve_karsilastirma.png` — Yörünge taraması, kol oranı karşılaştırması ve Hafta 4 $\det(J)$ önizlemesi

## Çalıştırma

1. `.ipynb` dosyasını Google Colab'da açıp sırasıyla 3 kod hücresini çalıştırın.
2. Yerelde çalıştırmak için:

```bash
pip install -r requirements.txt
jupyter notebook hafta3_2r_ileri_kinematik_ve_gorsellestirme.ipynb
