Here is an outline of the steps for preparing a Sanskrit text for translation on Bilara.

## prepare HTML

This is assuming we are preparing root text only, not root + translation.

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
8. If data other than regular text content is present, make sure it is wrapped as `<reference>`, `<comment>`, or `<variant>`.
9. Check that any other HTML in the file is well-formed and consistent with SC standards and usages.
10. Make sure all HTML uses `'single quotes'`. 
11. Create segments. 
    - Typically, use punctuation as the basis, then refine it by an initial reading of the text. It is much more efficient to get the segmenting right now than fix it later!
12. Wrap segments in `<segment>`.
12. Make sure `<reference>`, `<comment>`, and `<variant>` live *inside* `<segment>`.
13. Follow instructions [here](https://github.com/suttacentral/bilara-data/wiki/Overlapping-(text-critical)-markup-in-Bilara) for running HTML tidy and eliminating overlapping markup.

This will produce an HTML file something like the following.

```
<article id='sf276'>
<header>
<h1></h1>
<segment>Candrasūtra</segment>
</header>
<p>
<segment>evaṃ mayā śrutam</segment>
<segment>ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied></segment>
</p>
<p>
<segment>tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*</segment>
<supplied>/</supplied></p>
<p>
<segment><supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //</segment>
</p>
<p>
<segment>buddhavīra namas te 'stu vipramuktāya sarvataḥ<comment>Ed. bhitā but MS reads bhītā</comment></segment>
<segment>saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :<comment>Ed. buddha vīra</comment></segment>
</p>
<blockquote class='gatha'>
<p>
<segment><span class='verse-line'>arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ</span></segment>
<segment><span class='verse-line'>rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //</span></segment>
</p>
</blockquote>
<p>
<segment>bhagavān āha //</segment>
</p>
<p>
<segment>tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*</segment>
<segment>rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //</segment>
</p>
<p>
<segment>atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩</segment>
<segment>tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied></segment>
<segment><supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //</segment>
</p>
<p>
<segment>adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //</segment>
</p>
<p>
<segment>ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·</segment>
<segment>saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //</comment></segment>
</p>
<p>
<segment><supplied>rāhur avocat* //</supplied></segment>
</p>
<p>
<segment><supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ</segment>
<segment>ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*<comment>Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā</comment></segment>
</p>
<p>
<segment><supplied>baḍir vairocano 'vocat* /</supplied></segment>
<segment>x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied></segment>
<segment><supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce</comment></segment>
</p>
<p>
<segment><supplied>candrasūtraṃ samāptam* //</supplied></segment>
</p>
</article>
```

## prepare for bilara i/o

The HTML file must now be split into separate files, each with a single type of data, and each numbered with the same segments. Our utility bilara i/o is designed to do just that. So let's put the file in a form bilara i/o can consume.

1. Get rid of document-level HTML.
2. Put each segment on a separate line
3. Assign numbers per segment. [See spec for details](https://github.com/suttacentral/bilara-data/wiki/Bilara-segment-number-spec).

```
<article id='sf276'><header><h1 id='sf276:0.1'><segment>Candrasūtra</segment></h1></header>
<p><segment id='sf276:1.1'>evaṃ mayā śrutam</segment>
<segment id='sf276:1.2'>ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied></segment></p>
<p><segment id='sf276:2.1'>tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*</segment><supplied>/</supplied></p>
<p><segment id='sf276:3.1'><supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //</segment></p>
<p><segment id='sf276:4.1'>buddhavīra namas te 'stu vipramuktāya sarvataḥ<comment>Ed. bhitā but MS reads bhītā</comment></segment>
<segment id='sf276:4.2'>saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :<comment>Ed. buddha vīra</comment></segment></p>
<blockquote class='gatha.1'><p><segment id='sf276:5.1'><span class='verse-line.1'>arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ</span></segment>
<segment id='sf276:5.2'><span class='verse-line.1'>rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //</span></segment></p></blockquote>
<p><segment id='sf276:6.1'>bhagavān āha //</segment></p>
<p><segment id='sf276:7.1'>tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*</segment>
<segment id='sf276:7.2'>rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //</segment></p>
<p><segment id='sf276:8.1'>atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩</segment>
<segment id='sf276:8.2'>tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied></segment>
<segment id='sf276:8.3'><supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //</segment></p>
<p><segment id='sf276:9.1'>adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //</segment></p>
<p><segment id='sf276:10.1'>ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·</segment>
<segment id='sf276:10.2'>saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //</comment></segment></p>
<p><segment id='sf276:11.1'><supplied>rāhur avocat* //</supplied></segment></p>
<p><segment id='sf276:12.1'><supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ</segment>
<segment id='sf276:12.2'>ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*<comment>Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā</comment></segment></p>
<p><segment id='sf276:13.1'><supplied>baḍir vairocano 'vocat* /</supplied></segment>
<segment id='sf276:13.2'>x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied></segment>
<segment id='sf276:13.3'><supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce</comment></segment></p>
<p><segment id='sf276:14.1'><supplied>candrasūtraṃ samāptam* //</supplied></segment></p></article>
```

1. Now let's make a TSV file. Put each data type in a separate tab-separated column.
2. Use `{}` placeholder for HTML in every segment.
3. Remove unneeded HTML `segment`, `comment` etc. (because now data types are defined per column.)
4. Give each data-type the appropriate label (see TSV output of bilara i/o).

That gives us something like:

```
segment_id	html	root-san	comment
sf276:0.1	<article id='sf276'><header><h1>{}</h1></header>	Candrasūtra	
sf276:1.1	<p>{}	evaṃ mayā śrutam	
sf276:1.2	{}</p>	ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied>	
sf276:2.1	<p>{}</p>	tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*<supplied>/</supplied>	
sf276:3.1	<p>{}</p>	<supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //	Ed. bhitā but MS reads bhītā
sf276:4.1	<p>{}	buddhavīra namas te 'stu vipramuktāya sarvataḥ	Ed. buddha vīra
sf276:4.2	{}</p>	saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :	
sf276:5.1	<blockquote class='gatha'><p><span class='verse-line'>{}</span>	arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ	
sf276:5.2	<span class='verse-line'>{}</span></p></blockquote>	rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //	
sf276:6.1	<p>{}</p>	bhagavān āha //	
sf276:7.1	<p>{}	tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*	
sf276:7.2	{}</p>	rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //	
sf276:8.1	<p>{}	atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩	
sf276:8.2	{}	tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied>	
sf276:8.3	{}</p>	<supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //	
sf276:9.1	<p>{}</p>	adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //	
sf276:10.1	<p>{}	ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·	Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //
sf276:10.2	{}</p>	saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied>	
sf276:11.1	<p>{}</p>	<supplied>rāhur avocat* //</supplied>	
sf276:12.1	<p>{}	<supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ	Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā
sf276:12.2	{}</p>	ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*	
sf276:13.1	<p>{}	<supplied>baḍir vairocano 'vocat* /</supplied>	
sf276:13.2	{}	x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied>	Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce
sf276:13.3	{}</p>	<supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied>	
sf276:14.1	<p>{}</p></article>	<supplied>candrasūtraṃ samāptam* //</supplied>	
```

From here, we should be able to hand it over to bilara i/o. Save the file in `.scripts` and run: 

```
./sheet_import.py sf276.tsv
```

Good to go.

***

**Doing it the boring way, hopefully not needed!**

We can separate each data type.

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
  "sf276:1.2": "ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied>",
  "sf276:2.1": "tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam* <supplied>/</supplied></p>",
  "sf276:3.1": "<supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //",
  "sf276:4.1": "buddhavīra namas te 'stu vipramuktāya sarvataḥ",
  "sf276:4.2": "saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :",
  "sf276:5.1": "arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ ",
  "sf276:5.2": "rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //",
  "sf276:6.1": "bhagavān āha //",
  "sf276:6.2": "tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*",
  "sf276:6.3": "rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //",
  "sf276:7.1": "atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* /",
  "sf276:7.2": "tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied>",
  "sf276:7.3": "<supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //",
  "sf276:8.1": "adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //",
  "sf276:9.1": "ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·",
  "sf276:9.2": "saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied>",
  "sf276:10.1": "<supplied>rāhur avocat* //</supplied>",
  "sf276:10.2": "<supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ",
  "sf276:10.3": "ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*",
  "sf276:11.1": "<supplied>baḍir vairocano 'vocat* /</supplied>",
  "sf276:11.2": "x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied>",
  "sf276:11.3": "<supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied>",
  "sf276:12.1": "<supplied>candrasūtraṃ samāptam* //</supplied>"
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



