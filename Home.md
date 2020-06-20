### I.Motivation:
The modern technological era has brought about the Semantic Web, a developing and effective way to sort through and organize vast amounts of data on the Web. The Semantic Web, or Web 3.0, is intended to be an extension to the current Web (Web 2.0), enabling computers to communicate with humans better [1]. Its objective is to allow devices to understand complex concepts on the Web. The Semantic Web is beneficial to fields such as healthcare, business, government, and education.
Ontologies are a gateway to achieving the Semantic Web vision. An ontology is ``the formal, explicit specification of a shared conceptualization, which enables machines to comprehend meaning as well as share and reuse data''[2]. Building an ontology automatically is a significant and challenging work requiring Knowledge Acquisition Bottleneck[3]. Knowledge Acquisition is the method that helped to know the principles and ontologies needed for a knowledge-based system.
There is very little Arabic content on the Web. This research is intended to increase Arabic content to be proportional to English and Chinese content, which continues to grow on the Web. The Arabic language does not have a significant presence on the Web because it is a complicated language. It is highly inflectional, and for this reason, support is very limited from governments, scientific groups, and businesses.
The shortage of work on morphological analyzers that could recognize the different features and structure of the Arabic language or the incomplete work morphological analyzers makes it challenging to transfer the Arabic language onto the Internet[4]. This complexity creates limitations for the Arabic language to become more prominent on the Internet. Arabic language and scripts are unique in meaning since they are based on a representation style that eases the reading and understanding of the meanings of the sentences. Properly designed and programmed morphological analyzers on the Internet would deliver the correct interpretation to readers. The most significant obstacle is the representation style, it is the leading cause of difficulties for the morphological analyzers [4].

II.Objective:
This dissertation will examine ontology extraction with a focus on the traditional Arabic script and representation style to determine the viability of applying ontology in the extraction of relations between concepts. 

III. Contribution:
We extract the relationship between words to determine the type of synonyms and antonyms. This process is considered the beginning of the Hadiths WordNet (HWN).  Also, we create Hadiths ontology to extract the relationships between concepts. Finally, we also extract the relationship between concepts of Hadiths and other sources.

IV.Arabic Content:
In the early on, there was a desire and need to increase Arabic content on the Internet, as a significant imbalance existed when compared to English, Chinese, French, and other languages. This imbalance still exists, even while efforts and resources have been deployed to create more meaningful Arabic content. As the current year of 2020, the available content is still proportionally minimal when compared to other languages.

V.Reason Use Hadiths:
The reason to use the Hadiths instead of other Arabic books is because Hadiths contain the management of all aspects of our life, even old or new, customs, and culture in the Arabic world. So, this is an important reason to use Hadiths to organize many aspects of human life, either Muslims or non-Muslims, where it contains an explanation of the details of aspects of life that humans need.
There some benefits to use Hadiths:
{A}.It helps Islamic communities to function more efficiently. 
{B}. It helps someone to learn faith faster, making it easier to study the laws developed in different Arabic countries.
{C}.It helps others to understand the meanings of Hadiths better by using ontology representation.
{D}.It gives non-Muslim a view about teaching Islam to support its claims. 

VI.Method:
 We use the following four steps to build the ontology from the Arabic text (Riyadh as-Saliheen book). We create our ontology manually from text.
{First}, Select the domain and scope.
The selected domain is the Islamic knowledge domain. We selected Hadiths with unique collection of narration texts in Riyadh as-Saliheen to study and investigate. 
{Second}, Extracting the essential terms in the ontology from the domain we are selected. 
To extract the essential terms, we need to remove the frequent unnecessary stop words such prepositions, articles, and other words which are not the important words in a sentence. 
{Third}, Defining the concepts.
This step includes selecting the noun works to represent the classes and those nouns to represent instances within the ontology. Thus, generic words are concepts, student, Professor, course. Addition, Specific words are (instances) such as Salah, Austin, Semantic web.
{Fourth}, Defining the relationships between concepts.
This step is the essential step in which relationships build between extract concepts. This allows the use of patterns, such as Noun – verb – Noun, Noun(noun) – verb – Noun, etc.  

There are many Hadiths talk and handle all aspects of our life. For example, Health, Social, Purification, Malpractices in commerce, etc. 
As shown in Figure 1, Hadiths on the health side are many where the Prophet tells us about it, e.g., what happened today in the world, we mean here the COVID-19 crisis, the ensuing concern for humans health as decisions were issued of quarantine and curfew. So, Prophet Mohamed tells us about these diseases and quarantine.

For example The Hadith is ``Usamah bin Zaid (May Allah be pleased with him) said: The Prophet said, "If you get wind of the outbreak of plague in a land, do not enter it; and if it breaks out in a land in which you are, do not leave it.''[30]
![](https://github.com/salah0612943/Hadiths-Ontology/blob/master/Plague2.png)
Figure 1
Hadiths explain the Prohibition of Malpractices in Commerce and how to protect and cover you from fraud in trade. Hadiths are describing how to deal with selling and dealing in the markets and when to sell.  So we can  in this time greed and greed of traders and cheating to us. Also, Hadiths explain to us about avoiding selling on selling a brother or a friend because it is harmful to him. As shown in Figure 2.

For example The Hadith is ``Ibn `Umar (May Allah be pleased with them) said: The Messenger of Allah (PBUH) said, "Do not meet the merchandise till they arrive in the market''. [30].
![](https://github.com/salah0612943/Hadiths-Ontology/blob/master/Market.png)
Figure 2
VII.Searching and Output:
We process Hadiths, and then we use them to grow our ontology. Thus, we chose the book (Riyadh As-Saliheen) because it covers all aspects of life. This process can be done with any other Hadith book. We create our ontology manually from text.
To search in the Chapters (Topic) to get AlRawai (Person who narrator Hadith) and Hadiths. As shown in Figure 3, and Figure 4. In Figure 5 show the relationships between concepts in one Hadith.
![](https://github.com/salah0612943/Hadiths-Ontology/blob/master/calumny1.png)
Figure 3
![](https://github.com/salah0612943/Hadiths-Ontology/blob/master/calumny2.png)
Figure 4
![](https://github.com/salah0612943/Hadiths-Ontology/blob/master/Realationship.png)
Figure 5
