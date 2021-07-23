Here is an outline of the steps for preparing a Sanskrit text for translation on Bilara.

## prepare HTML

1. Select a source text. 
   - Let’s assume our text is the Candrasūtra.
2. If the text is already on SC, identify it by its project and UID. 
   - project = `sf`, UID = `sf276`
   - If it is not on SC, assign a project and UID.
3. Add the folder named with the SC UID to the appropriate project in `publication-sources`.
   - `bilara-data/.publication-sources/sf/sf276`
4. Copy the source file or files to the folder. 
   - Keep the original file name: `sa_candrasUtra.xml`
5. Make an HTML file from a local copy of the text.
6. Delete all front and end matter, including metadata etc.
7. Ensure the HTML file is well-structured with appropriate heading and `<p>` tags. Occasionally other semantic tags such as lists might be used. Ensure each text is wrapped in `<article id='uid'>`, and each `<h1>` is wrapped in `<header>`.
7. Add paragraph numbers of the form `<p id='sf276:1'>`. Remember, headings take zeroth level.
   - Paragraph increments are usually added to `<hX>`, `<p>`, `<ul>`, `<ol>`, `<dl>`. However do not be rigid about this, especially to keep consistency with source text. 
8. If data other than regular text content is present, make sure it is wrapped as `<span class='reference'>`, `<span class='comment'>`, or `<span class='variant'>`.
9. Check that any other HTML in the file is well-formed and consistent with SC standards and usages.
10. Make sure all HTML uses `'single quotes'`. 
11. Create segments. 
    - Typically, use punctuation as the basis, then refine it by an initial reading of the text. It is much more efficient to get the segmenting right now than fix it later!
12. Wrap segments in `<span class='root'>` (and `<span class='translation'>` if there is one).
    - Each `<span class='root'>` is a single “segment” and will be assigned a segment number.
12. Make sure any inline tags (such as `<i>`) are contained within `<span class='root'>`, not crossing segment barriers, else it will create HTML weirdness.
12. Make sure `<span class='reference'>`, `<span class='comment'>`, and `<span class='variant'>` live *inside* `<span class='root'>`.
13. Run `tidy –doctype html5 –output-html 1 –tidy-mark 0 –quiet 1 –output-encoding utf8 -w 0 –show-warnings 0 -m  *.html`
    - fix any errors.

This will produce an HTML file something like the following.

```
<!DOCTYPE html>
<html>
<head>
<title></title>
</head>
<body>
<article id='sf276'>
<header>
<h1 id='sf276:0'><span class='root'>Candrasūtra</span></h1>
</header>
<p id='sf276:1'><span class='root'>evaṃ mayā śrutam</span> <span class='root'>ekasama<i>yaṃ bhagavāñ</i> śrāvastyāṃ viharati jet<i>a</i>v<i>a</i>n<i>a</i> anāthapiṇḍad<i>ā</i>r<i>ā</i>m<i>e /</i></span></p>
<p id='sf276:2'><span class='root'>tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*</span> <i>/</i></p>
<p id='sf276:3'><span class='root'><i>atha</i> yā devatā tasmiṃ<i>ś</i> candramaṇḍala adhyuṣitā sā bhītā trast<i>ā</i> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<i>pajagāma /</i> upetya bha<i>ga</i>v<i>a</i>tpādau śirasā <i>vanditvaikāṃ</i>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //</span></p>
<p id='sf276:4'><span class='root'>buddhavīra namas te 'stu vipramuktāya sarvataḥ<span class='comment'>Ed. bhitā but MS reads bhītā</span></span> <span class='root'>saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :<span class='comment'>Ed. buddha vīra</span></span></p>
<blockquote class='gatha'>
<p id='sf276:5'><span class='verse-line'><span class='root'>arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ</span></span> <span class='verse-line'><span class='root'>rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //</span></span></p>
</blockquote>
<p id='sf276:6'><span class='root'>bhagavān āha //</span></p>
<p><span class='root'>tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<i>v</i>iśuddhavarcasam*</span> <span class='root'>rāho ś<i>a</i>śāṅkaṃ grasa māntarīkṣe praj<i>ā</i>pr<i>a</i>dīpaṃ drutam utsṛjainam* //</span></p>
<p id='sf276:7'><span class='root'>atha rāhuṇā as<i>u</i>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩</span> <span class='root'>tataḥ sa<i>ṃ</i>tvaramāṇo 'sau rāhuś candram avāsṛ<i>jat*</i></span> <span class='root'><i>saṃsvinnagātro vya</i>thitaḥ saṃbhr<i>ānta āturo ya</i>thā //</span></p>
<p id='sf276:8'><span class='root'>adrākṣīd baḍir vairocano <i>rāhuṇā</i> asurendreṇa tvaritatvaritaṃ candr<i>a</i>maṇḍala<i>m utsṛṣṭam* / dṛṣṭvā ca baḍi</i>r gāthāṃ babhāṣe //</span></p>
<p id='sf276:9'><span class='root'>ki<i>ṃ</i> nu sa<i>ṃ</i>tv<i>aramāṇas</i> tv<i>aṃ</i> rāhuś candraṃ vimuñcasi ·</span> <span class='root'>saṃsvinnagātro vyathitaḥ saṃ<i>bhrānta āturo yathā</i> <i>//</i><span class='comment'>Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //</span></span></p>
<p id='sf276:10'><span class='root'><i>rāhur avocat* //</i></span></p>
<p><span class='root'><i>sa</i>ptadhā me sphalen mūrdhā <i>jīvan na sukha</i>m āp<i>nu</i>yāṃ</span> <span class='root'>ta<i>tra buddh</i>ābhigītena muñceyaṃ śaśinaṃ na cet*<span class='comment'>Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā</span></span></p>
<p id='sf276:11'><span class='root'><i>baḍir vairocano 'vocat* /</i></span> <span class='root'>x x x x x - - - x x x x madarśi<i>nāṃ</i></span> <span class='root'><i>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</i><span class='comment'>Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce</span></span></p>
<p id='sf276:12'><span class='root'><i>candrasūtraṃ samāptam* //</i></span></p>
</article>
</body>
</html>
```

## prepare JSON

The HTML file must now be split into separate files, each with a single type of data, and each numbered with the same segments.

This should be automated by a script, and I hope it is possible to simply run the script over HTML such as that above.

To do it manually, I would follow these steps.

1. Get rid of document-level HTML.
2. Put each segment on a separate line

```
<article id='sf276'><header><h1 id='sf276:0'><span class='root'>Candrasūtra</span></h1></header>
<p id='sf276:1'><span class='root'>evaṃ mayā śrutam</span>
<span class='root'>ekasama<i>yaṃ bhagavāñ</i> śrāvastyāṃ viharati jet<i>a</i>v<i>a</i>n<i>a</i> anāthapiṇḍad<i>ā</i>r<i>ā</i>m<i>e /</i></span></p>
<p id='sf276:2'><span class='root'>tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*</span> <i>/</i></p>
<p id='sf276:3'><span class='root'><i>atha</i> yā devatā tasmiṃ<i>ś</i> candramaṇḍala adhyuṣitā sā bhītā trast<i>ā</i> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<i>pajagāma /</i> upetya bha<i>ga</i>v<i>a</i>tpādau śirasā <i>vanditvaikāṃ</i>te ‘sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //</span></p>
<p id='sf276:4'><span class='root'>buddhavīra namas te ‘stu vipramuktāya sarvataḥ<span class='comment'>Ed. bhitā but MS reads bhītā</span></span>
<span class='root'>saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :<span class='comment'>Ed. buddha vīra</span></span></p>
<blockquote class='gatha'><p id='sf276:5'><span class='verse-line'><span class='root'>arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ</span></span> 
<span class='verse-line'><span class='root'>rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //</span></span></p></blockquote>
<p id='sf276:6'><span class='root'>bhagavān āha //</span></p>
<p><span class='root'>tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<i>v</i>iśuddhavarcasam*</span>
<span class='root'>rāho ś<i>a</i>śāṅkaṃ grasa māntarīkṣe praj<i>ā</i>pr<i>a</i>dīpaṃ drutam utsṛjainam* //</span></p>
<p id='sf276:7'><span class='root'>atha rāhuṇā as<i>u</i>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩</span>
<span class='root'>tataḥ sa<i>ṃ</i>tvaramāṇo ‘sau rāhuś candram avāsṛ<i>jat*</i></span>
<span class='root'><i>saṃsvinnagātro vya</i>thitaḥ saṃbhr<i>ānta āturo ya</i>thā //</span></p>
<p id='sf276:8'><span class='root'>adrākṣīd baḍir vairocano <i>rāhuṇā</i> asurendreṇa tvaritatvaritaṃ candr<i>a</i>maṇḍala<i>m utsṛṣṭam* / dṛṣṭvā ca baḍi</i>r gāthāṃ babhāṣe //</span></p>
<p id='sf276:9'><span class='root'>ki<i>ṃ</i> nu sa<i>ṃ</i>tv<i>aramāṇas</i> tv<i>aṃ</i> rāhuś candraṃ vimuñcasi ·</span>
<span class='root'>saṃsvinnagātro vyathitaḥ saṃ<i>bhrānta āturo yathā</i> <i>//</i><span class='comment'>Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //</span></span></p>
<p id='sf276:10'><span class='root'><i>rāhur avocat* //</i></span></p>
<p><span class='root'><i>sa</i>ptadhā me sphalen mūrdhā <i>jīvan na sukha</i>m āp<i>nu</i>yāṃ</span>
<span class='root'>ta<i>tra buddh</i>ābhigītena muñceyaṃ śaśinaṃ na cet*<span class='comment'>Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā</span></span></p>
<p id='sf276:11'><span class='root'><i>baḍir vairocano ‘vocat* /</i></span>
<span class='root'>x x x x x - - - x x x x madarśi<i>nāṃ</i></span>
<span class='root'><i>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</i><span class='comment'>Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce</span></span></p>
<p id='sf276:12'><span class='root'><i>candrasūtraṃ samāptam* //</i></span></p></article>
```

1. Now put each data type in a separate tab-separated column.
2. Use `{}` placeholder for HTML in every segment.
2. Replace inline HTML with nilakkhana
3. Remove unneeded HTML `.root`, `.comment` etc. (because now data types are defined per column.)
4. Assign segment numbers.

That gives us something like:

```
sf276:0.1	<article id='sf276'><header><h1>{}</h1></header>	Candrasūtra	
sf276:1.1	<p>{}	evaṃ mayā śrutam	
sf276:1.2	{}</p>	ekasama_yaṃ bhagavāñ_ śrāvastyāṃ viharati jet_a_v_a_n_a_ anāthapiṇḍad_ā_r_ā_m_e /_	
sf276:2.1	<p>{}	tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam* _/_</p>	
sf276:3.1	<p>{}</p>	_atha_ yā devatā tasmiṃ_ś_ candramaṇḍala adhyuṣitā sā bhītā trast_ā_ saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno_pajagāma /_ upetya bha_ga_v_a_tpādau śirasā _vanditvaikāṃ_te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //	
sf276:4.1	<p>{}	buddhavīra namas te 'stu vipramuktāya sarvataḥ	Ed. bhitā but MS reads bhītā
sf276:4.2	{}</p>	saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :	Ed. buddha vīra
sf276:5.1	<blockquote class='gatha'><p><span class='verse-line'>{}</span>	arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ 	
sf276:5.2	<span class='verse-line'>{}</span></p></blockquote>	rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //	
sf276:6.1	<p>{}</p>	bhagavān āha //	
sf276:6.2	<p>{}	tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla_v_iśuddhavarcasam*	
sf276:6.3	{}</p>	rāho ś_a_śāṅkaṃ grasa māntarīkṣe praj_ā_pr_a_dīpaṃ drutam utsṛjainam* //	
sf276:7.1	<p>{}	atha rāhuṇā as_u_rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* /	
sf276:7.2	{}	tataḥ sa_ṃ_tvaramāṇo 'sau rāhuś candram avāsṛ_jat*_	
sf276:7.3	{}</p>	_saṃsvinnagātro vya_thitaḥ saṃbhr_ānta āturo ya_thā //	
sf276:8.1	<p>{}</p>	adrākṣīd baḍir vairocano _rāhuṇā_ asurendreṇa tvaritatvaritaṃ candr_a_maṇḍala_m utsṛṣṭam* / dṛṣṭvā ca baḍi_r gāthāṃ babhāṣe //	
sf276:9.1	<p>{}	ki_ṃ_ nu sa_ṃ_tv_aramāṇas_ tv_aṃ_ rāhuś candraṃ vimuñcasi ·	
sf276:9.2	{}</p>	saṃsvinnagātro vyathitaḥ saṃ_bhrānta āturo yathā_ _//_	Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //
sf276:10.1	<p>{}</p>	_rāhur avocat* //_	
sf276:10.2	<p>{}	_sa_ptadhā me sphalen mūrdhā _jīvan na sukha_m āp_nu_yāṃ	
sf276:10.3	{}</p>	ta_tra buddh_ābhigītena muñceyaṃ śaśinaṃ na cet*	Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā
sf276:11.1	<p>{}	_baḍir vairocano 'vocat* /_	
sf276:11.2	{}	x x x x x - - - x x x x madarśi_nāṃ_	
sf276:11.3	{}</p>	_teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //_	Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce
sf276:12.1	<p>{}</p></article>	_candrasūtraṃ samāptam* //_	
```

Okay, now we can separate each data type.

`/html/sf276.json`

```
{
  "sf276:0.1": "<article id='sf276'><header><h1>{}</h1></header>",
  "sf276:1.1": "<p>{}",
  "sf276:1.2": "{}</p>",
  "sf276:2.1": "<p>{}",
  "sf276:3.1": "<p>{}</p>",
  "sf276:4.1": "<p>{}",
  "sf276:4.2": "{}</p>",
  "sf276:5.1": "<blockquote class='gatha'><p><span class='verse-line'>{}</span>",
  "sf276:5.2": "<span class='verse-line'>{}</span></p></blockquote>",
  "sf276:6.1": "<p>{}</p>",
  "sf276:6.2": "<p>{}",
  "sf276:6.3": "{}</p>",
  "sf276:7.1": "<p>{}",
  "sf276:7.2": "{}",
  "sf276:7.3": "{}</p>",
  "sf276:8.1": "<p>{}</p>",
  "sf276:9.1": "<p>{}",
  "sf276:9.2": "{}</p>",
  "sf276:10.1": "<p>{}</p>",
  "sf276:10.2": "<p>{}",
  "sf276:10.3": "{}</p>",
  "sf276:11.1": "<p>{}",
  "sf276:11.2": "{}",
  "sf276:11.3": "{}</p>",
  "sf276:12.1": "<p>{}</p></article>"
}
```

`/root/sf276.json`

```
{
  "sf276:0.1": "Candrasūtra",
  "sf276:1.1": "evaṃ mayā śrutam",
  "sf276:1.2": "ekasama_yaṃ bhagavāñ_ śrāvastyāṃ viharati jet_a_v_a_n_a_ anāthapiṇḍad_ā_r_ā_m_e /_",
  "sf276:2.1": "tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam* _/_</p>",
  "sf276:3.1": "_atha_ yā devatā tasmiṃ_ś_ candramaṇḍala adhyuṣitā sā bhītā trast_ā_ saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno_pajagāma /_ upetya bha_ga_v_a_tpādau śirasā _vanditvaikāṃ_te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //",
  "sf276:4.1": "buddhavīra namas te 'stu vipramuktāya sarvataḥ",
  "sf276:4.2": "saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :",
  "sf276:5.1": "arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ ",
  "sf276:5.2": "rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //",
  "sf276:6.1": "bhagavān āha //",
  "sf276:6.2": "tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla_v_iśuddhavarcasam*",
  "sf276:6.3": "rāho ś_a_śāṅkaṃ grasa māntarīkṣe praj_ā_pr_a_dīpaṃ drutam utsṛjainam* //",
  "sf276:7.1": "atha rāhuṇā as_u_rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* /",
  "sf276:7.2": "tataḥ sa_ṃ_tvaramāṇo 'sau rāhuś candram avāsṛ_jat*_",
  "sf276:7.3": "_saṃsvinnagātro vya_thitaḥ saṃbhr_ānta āturo ya_thā //",
  "sf276:8.1": "adrākṣīd baḍir vairocano _rāhuṇā_ asurendreṇa tvaritatvaritaṃ candr_a_maṇḍala_m utsṛṣṭam* / dṛṣṭvā ca baḍi_r gāthāṃ babhāṣe //",
  "sf276:9.1": "ki_ṃ_ nu sa_ṃ_tv_aramāṇas_ tv_aṃ_ rāhuś candraṃ vimuñcasi ·",
  "sf276:9.2": "saṃsvinnagātro vyathitaḥ saṃ_bhrānta āturo yathā_ _//_",
  "sf276:10.1": "_rāhur avocat* //_",
  "sf276:10.2": "_sa_ptadhā me sphalen mūrdhā _jīvan na sukha_m āp_nu_yāṃ",
  "sf276:10.3": "ta_tra buddh_ābhigītena muñceyaṃ śaśinaṃ na cet*",
  "sf276:11.1": "_baḍir vairocano 'vocat* /_",
  "sf276:11.2": "x x x x x - - - x x x x madarśi_nāṃ_",
  "sf276:11.3": "_teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //_",
  "sf276:12.1": "_candrasūtraṃ samāptam* //_"
}
```

`/comment/sf276.json`

```
{
  "sf276:4.1": "Ed. bhitā but MS reads bhītā",
  "sf276:4.2": "Ed. buddha vīra",
  "sf276:9.2": "Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //",
  "sf276:10.3": "Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā",
  "sf276:11.3": "Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce"
}
```

## add to bilara-data

Now enjoy the bliss of translating!
