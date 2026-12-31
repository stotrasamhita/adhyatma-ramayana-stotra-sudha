# अध्यात्मरामायणस्तोत्रसुधा

The stotras, stutis and upadeśas of the Adhyātma Rāmāyaṇa, 41 in all, one folder for each kāṇḍa. `adhyatma-ramayana-stotra-sudha.tex` is the book, in the order of the text.

The files were in [stotra-sangrahah](https://github.com/stotrasamhita/stotra-sangrahah), in `stotras/adhyatma-ramayana-stotras/`, from December 2017; their earlier history is there. The book was the compilation अध्यात्मरामायण-स्तोत्राणि. The full text is in [adhyatmaramayanam](https://github.com/stotrasamhita/adhyatmaramayanam).

## Text

The verses come from [AdhyatmaRamayanam](https://github.com/stotrasamhita/AdhyatmaRamayanam); each carries its sarga and verse number as a comment (`%1-44`; `cd` for a second half), and the folder gives the kāṇḍa. **Correct a verse there, not here:** once a day `sync_verses.py` of [itihaasa-styles](https://github.com/stotrasamhita/itihaasa-styles) copies the verses that have changed and pushes them to this repository. `source-exceptions.tsv` lists the verses that differ on purpose.

## Building

```bash
latexmk -xelatex adhyatma-ramayana-stotra-sudha.tex
```

It needs XeLaTeX and the fonts Sanskrit 2003 and Candara. `shloka.sty`, `autocols.sty`, `devata.sty`, `preamble.tex` and `devata-images/` are copies from [stotra-sangrahah](https://github.com/stotrasamhita/stotra-sangrahah), so that this folder builds by itself.

## Stotras shared with स्तोत्रमहोदधिः

This repository has the complete collection. [स्तोत्रमहोदधिः](https://github.com/stotrasamhita/stotra-sangrahah) has only a selection from it, as copies. `shared.tsv` lists the stotras kept in both places, and with the two repositories side by side,

```bash
python3 check_shared.py
```

shows any whose text differs. Their verses are synced from the full text in both; **correct anything else in both.** When another one is taken into स्तोत्रमहोदधिः, add its line to `shared.tsv`.

## The stotras

| Kāṇḍa | Stotra | File |
|---|---|---|
| बालकाण्डः | राम हृदयम् | `kanda-1/RamaHrdayam.tex` |
| बालकाण्डः | कौसल्याकृत-रामस्तोत्रम् | `kanda-1/KausalyakrtaRamaStotram.tex` |
| बालकाण्डः | अहल्याकृत-रामस्तोत्रम् | `kanda-1/AhalyakrtaRamaStotram.tex` |
| बालकाण्डः | जनककृत-रामस्तुतिः | `kanda-1/JanakakrtaRamaStuti.tex` |
| बालकाण्डः | परशुरामकृत-रामस्तोत्रम् | `kanda-1/ParashuramakrtaRamaStotram.tex` |
| अयोध्याकाण्डः | नारद-राम-संवादः | `kanda-2/NaradaRamaSamvada.tex` |
| अयोध्याकाण्डः | राम-सम्भाषणम् | `kanda-2/RamaSambhashanam.tex` |
| अयोध्याकाण्डः | लक्ष्मण-सम्भाषणम् | `kanda-2/LakshmanaSambhashanam.tex` |
| अयोध्याकाण्डः | वाल्मीकीरित-रामस्थानवर्णनम् | `kanda-2/ValmikiRamaSthanaVarnanam.tex` |
| अयोध्याकाण्डः | वसिष्ठोपदेशः | `kanda-2/Vasishthopadesha.tex` |
| अरण्यकाण्डः | विराधकृतं रामस्तोत्रम् | `kanda-3/ViradhakrtaRamaStotram.tex` |
| अरण्यकाण्डः | सुतीक्ष्णकृतं रामस्तोत्रम् | `kanda-3/SutikshnakrtaRamaStotram.tex` |
| अरण्यकाण्डः | अगस्त्यकृत-रामस्तुतिः | `kanda-3/AgastyakrtaRamaStuti.tex` |
| अरण्यकाण्डः | ज्ञान-विज्ञानोपदेशः | `kanda-3/JnanaVijnanopadesha.tex` |
| अरण्यकाण्डः | जटायुकृत-रामस्तोत्रम् | `kanda-3/JatayukrtaRamaStotram.tex` |
| अरण्यकाण्डः | कबन्धकृत-रामस्तोत्रम् | `kanda-3/KabandhakrtaRamaStotram.tex` |
| अरण्यकाण्डः | नवविधभक्तिवर्णनम् | `kanda-3/NavavidhabhaktiVarnanam.tex` |
| किष्किन्धाकाण्डः | सुग्रीवकृत-रामस्तोत्रम् | `kanda-4/SugrivakrtaRamaStotram.tex` |
| किष्किन्धाकाण्डः | तारायै  रामस्य  तत्त्वोपदेशः | `kanda-4/TaraTattvopadesha.tex` |
| किष्किन्धाकाण्डः | क्रियायोगः | `kanda-4/KriyaYoga.tex` |
| किष्किन्धाकाण्डः | रामावताररहस्यम् | `kanda-4/RamavataraRahasyam.tex` |
| किष्किन्धाकाण्डः | स्वयम्प्रभा-मोक्षः | `kanda-4/SvayamprabhaMoksha.tex` |
| किष्किन्धाकाण्डः | चन्द्रमोपदेशः | `kanda-4/Chandramopadesha.tex` |
| सुन्दरकाण्डः | रामकथाकथनम् | `kanda-5/RamakathaKathanam.tex` |
| सुन्दरकाण्डः | हनूमत्सम्भाषणम् | `kanda-5/HanumatSambhashanam.tex` |
| युद्धकाण्डः | विभीषणकृतं  रामस्तोत्रम् | `kanda-6/VibhishanakrtaRamaStotram.tex` |
| युद्धकाण्डः | शुकसम्भाषणम् | `kanda-6/ShukaSambhashanam.tex` |
| युद्धकाण्डः | कालनेमिसम्भाषणम् | `kanda-6/KalanemiSambhashanam.tex` |
| युद्धकाण्डः | कुम्भकर्णसम्भाषणम् | `kanda-6/KumbhakarnaSambhashanam.tex` |
| युद्धकाण्डः | नारदस्तुतिः | `kanda-6/NaradaStuti.tex` |
| युद्धकाण्डः | मन्दोदरी-रावण-संवादः | `kanda-6/MandodariRavanaSamvada.tex` |
| युद्धकाण्डः | लक्ष्मणोपदेशः | `kanda-6/Lakshmanopadesha.tex` |
| युद्धकाण्डः | ब्रह्मेन्द्रदेवतादि  स्तुतिः | `kanda-6/DevaStuti.tex` |
| युद्धकाण्डः | भरद्वाजकृत-रामस्तुतिः | `kanda-6/BharadwajakrtaRamaStuti.tex` |
| युद्धकाण्डः | शिवकृत-रामस्तुतिः | `kanda-6/ShivakrtaRamaStuti.tex` |
| उत्तरकाण्डः | अगस्त्यद्वारा  रामस्वरूपकथनम् | `kanda-7/AgastyaDwaraRamaSwarupaKathanam.tex` |
| उत्तरकाण्डः | रावणसनत्कुमार-संवाद-कथा | `kanda-7/RavanaSanatkumaraSamvadaKatha.tex` |
| उत्तरकाण्डः | रामगीता | `kanda-7/RamaGita.tex` |
| उत्तरकाण्डः | वाल्मीक्योपदेशः | `kanda-7/Valmikyopadesha.tex` |
| उत्तरकाण्डः | वाली-सुग्रीव-कथा | `kanda-7/ValiSugrivaKatha.tex` |
| उत्तरकाण्डः | रामोपदेशः | `kanda-7/Ramopadesha-UttaraKanda.tex` |
