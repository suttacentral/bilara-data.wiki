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
<h1 id='sf276:0'></h1>
<segment>Candrasūtra</segment>
</header>
<p id='sf276:1'>
<segment>evaṃ mayā śrutam</segment>
<segment>ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied></segment>
</p>
<p id='sf276:2'>
<segment>tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*</segment>
<supplied>/</supplied></p>
<p id='sf276:3'>
<segment><supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //</segment>
</p>
<p id='sf276:4'>
<segment>buddhavīra namas te 'stu vipramuktāya sarvataḥ<comment>Ed. bhitā but MS reads bhītā</comment></segment>
<segment>saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :<comment>Ed. buddha vīra</comment></segment>
</p>
<blockquote class='gatha'>
<p id='sf276:5'>
<segment><span class='verse-line'>arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ</span></segment>
<segment><span class='verse-line'>rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //</span></segment>
</p>
</blockquote>
<p id='sf276:6'>
<segment>bhagavān āha //</segment>
</p>
<p>
<segment>tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*</segment>
<segment>rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //</segment>
</p>
<p id='sf276:7'>
<segment>atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩</segment>
<segment>tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied></segment>
<segment><supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //</segment>
</p>
<p id='sf276:8'>
<segment>adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //</segment>
</p>
<p id='sf276:9'>
<segment>ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·</segment>
<segment>saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //</comment></segment>
</p>
<p id='sf276:10'>
<segment><supplied>rāhur avocat* //</supplied></segment>
</p>
<p>
<segment><supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ</segment>
<segment>ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*<comment>Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā</comment></segment>
</p>
<p id='sf276:11'>
<segment><supplied>baḍir vairocano 'vocat* /</supplied></segment>
<segment>x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied></segment>
<segment><supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce</comment></segment>
</p>
<p id='sf276:12'>
<segment><supplied>candrasūtraṃ samāptam* //</supplied></segment>
</p>
</article>
```

## prepare JSON

The HTML file must now be split into separate files, each with a single type of data, and each numbered with the same segments.

This should be automated by a script, and I hope it is possible to simply run the script over HTML such as that above.

To do it manually, I would follow these steps.

1. Get rid of document-level HTML.
2. Put each segment on a separate line

```
<article id='sf276'><header><h1 id='sf276:0'><segment>Candrasūtra</segment></h1></header>
<p id='sf276:1'><segment>evaṃ mayā śrutam</segment>
<segment>ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied></segment></p>
<p id='sf276:2'><segment>tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam*</segment>
<supplied>/</supplied></p>
<p id='sf276:3'><segment><supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //</segment></p>
<p id='sf276:4'><segment>buddhavīra namas te 'stu vipramuktāya sarvataḥ<comment>Ed. bhitā but MS reads bhītā</comment></segment>
<segment>saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :<comment>Ed. buddha vīra</comment></segment></p>
<blockquote class='gatha'><p id='sf276:5'><segment><span class='verse-line'>arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ</span></segment>
<segment><span class='verse-line'>rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //</span></segment></p></blockquote>
<p id='sf276:6'><segment>bhagavān āha //</segment></p>
<p><segment>tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*</segment>
<segment>rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //</segment></p>
<p id='sf276:7'><segment>atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* ⟨/⟩</segment>
<segment>tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied></segment>
<segment><supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //</segment></p>
<p id='sf276:8'><segment>adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //</segment></p>
<p id='sf276:9'><segment>ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·</segment>
<segment>saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //</comment></segment></p>
<p id='sf276:10'><segment><supplied>rāhur avocat* //</supplied></segment></p>
<p><segment><supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ</segment>
<segment>ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*<comment>Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā</comment></segment></p>
<p id='sf276:11'><segment><supplied>baḍir vairocano 'vocat* /</supplied></segment>
<segment>x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied></segment>
<segment><supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied><comment>Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce</comment></segment></p>
<p id='sf276:12'><segment><supplied>candrasūtraṃ samāptam* //</supplied></segment></p></article>
```

1. Now put each data type in a separate tab-separated column.
2. Use `{}` placeholder for HTML in every segment.
3. Remove unneeded HTML `segment`, `comment` etc. (because now data types are defined per column.)
4. Assign segment numbers.

That gives us something like:

```
sf276:0.1	<article id='sf276'><header><h1>{}</h1></header>	Candrasūtra	
sf276:1.1	<p>{}	evaṃ mayā śrutam	
sf276:1.2	{}</p>	ekasama<supplied>yaṃ bhagavāñ</supplied> śrāvastyāṃ viharati jet<supplied>a</supplied>v<supplied>a</supplied>n<supplied>a</supplied> anāthapiṇḍad<supplied>ā</supplied>r<supplied>ā</supplied>m<supplied>e /</supplied>	
sf276:2.1	<p>{}	tena khalu samayena rāhuṇā asurendreṇa sarvaṃ candramaṇḍalam āvṛtam* <supplied>/</supplied></p>	
sf276:3.1	<p>{}</p>	<supplied>atha</supplied> yā devatā tasmiṃ<supplied>ś</supplied> candramaṇḍala adhyuṣitā sā bhītā trast<supplied>ā</supplied> saṃvignā āhṛṣṭaromakūpā yena bhagavāṃs teno<supplied>pajagāma /</supplied> upetya bha<supplied>ga</supplied>v<supplied>a</supplied>tpādau śirasā <supplied>vanditvaikāṃ</supplied>te 'sthād ekāntasthitā sā devatā tasyāṃ velāyāṃ gāthā babhāṣe //	
sf276:4.1	<p>{}	buddhavīra namas te 'stu vipramuktāya sarvataḥ	Ed. bhitā but MS reads bhītā
sf276:4.2	{}</p>	saṃbādhapratipannāsmi tasya me śaraṇaṃ bhava :	Ed. buddha vīra
sf276:5.1	<blockquote class='gatha'><p><span class='verse-line'>{}</span>	arhantaṃ sugataṃ loke candramāḥ śaraṇaṃ gataḥ 	
sf276:5.2	<span class='verse-line'>{}</span></p></blockquote>	rāhoś candramasaṃ muñca buddhā lokānukampakāḥ //	
sf276:6.1	<p>{}</p>	bhagavān āha //	
sf276:6.2	<p>{}	tamonudaṃ taṃ nabhasi prabhākaraṃ virocanaṃ śukla<supplied>v</supplied>iśuddhavarcasam*	
sf276:6.3	{}</p>	rāho ś<supplied>a</supplied>śāṅkaṃ grasa māntarīkṣe praj<supplied>ā</supplied>pr<supplied>a</supplied>dīpaṃ drutam utsṛjainam* //	
sf276:7.1	<p>{}	atha rāhuṇā as<supplied>u</supplied>rendreṇa tvaritatvaritaṃ candramaṇḍalam utsṛṣṭam* /	
sf276:7.2	{}	tataḥ sa<supplied>ṃ</supplied>tvaramāṇo 'sau rāhuś candram avāsṛ<supplied>jat*</supplied>	
sf276:7.3	{}</p>	<supplied>saṃsvinnagātro vya</supplied>thitaḥ saṃbhr<supplied>ānta āturo ya</supplied>thā //	
sf276:8.1	<p>{}</p>	adrākṣīd baḍir vairocano <supplied>rāhuṇā</supplied> asurendreṇa tvaritatvaritaṃ candr<supplied>a</supplied>maṇḍala<supplied>m utsṛṣṭam* / dṛṣṭvā ca baḍi</supplied>r gāthāṃ babhāṣe //	
sf276:9.1	<p>{}	ki<supplied>ṃ</supplied> nu sa<supplied>ṃ</supplied>tv<supplied>aramāṇas</supplied> tv<supplied>aṃ</supplied> rāhuś candraṃ vimuñcasi ·	
sf276:9.2	{}</p>	saṃsvinnagātro vyathitaḥ saṃ<supplied>bhrānta āturo yathā</supplied> <supplied>//</supplied>	Cf. Pelliot Sanskrit bleu 449 Ac: /// ro yathā //
sf276:10.1	<p>{}</p>	<supplied>rāhur avocat* //</supplied>	
sf276:10.2	<p>{}	<supplied>sa</supplied>ptadhā me sphalen mūrdhā <supplied>jīvan na sukha</supplied>m āp<supplied>nu</supplied>yāṃ	
sf276:10.3	{}</p>	ta<supplied>tra buddh</supplied>ābhigītena muñceyaṃ śaśinaṃ na cet*	Cf. Pelliot Sanskrit bleu 449 Ac: rāhu prāha // saptadhā me sphal[e] mūrdhā
sf276:11.1	<p>{}	<supplied>baḍir vairocano 'vocat* /</supplied>	
sf276:11.2	{}	x x x x x - - - x x x x madarśi<supplied>nāṃ</supplied>	
sf276:11.3	{}</p>	<supplied>teṣāṃ gāthābhigītena rāhuś candraṃ vimuñcati //</supplied>	Cf. Pelliot Sanskrit bleu 449 Ad: + + + + + .. .. .. .. .. .. .. (bh)i(g)itena muñce
sf276:12.1	<p>{}</p></article>	<supplied>candrasūtraṃ samāptam* //</supplied>	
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

## add to bilara-data

Now enjoy the bliss of translating!
