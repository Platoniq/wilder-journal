---
layout: article
volume-uid: wilder-journal-3
category: interviews
published: true
featured: false
date: 2026-12-04T11:44:00.000+01:00
date-updated: 2026-12-04T11:44:00.000+01:00
article-order: 4
uid: memory-democracy-control
title: Who controls the memory of democracy? From knowledge graphs to
  technological emancipation
description: "From knowledge graphs to technological emancipation: how can we
  connect civic participation data without losing sight of disagreement,
  emotions and the autonomy of those who participate?"
author: Olivier Schulbaum
interviewee: Simone Vagnoni
cover:
  path: /media/articles/heroes/simone.jpg
  mobile: /media/articles/mobile/simone.jpg
  thumbnail: /media/articles/thumbnails/simone.jpg
related_article_uids:
  - Against-Administrative-Obscurantism
  - web-dubois-data
  - coding-violence-archive
stickers:
  layout: layout-none
  sticker_one_animation: animation-none
  sticker_two_animation: animation-none
call_to_action: cta-newsletter
image:
  path: /media/articles/social/simone.jpg
---


How can we build a shared democratic memory without turning civic participation into another form of surveillance? [Simone Vagnoni](https://www.unibo.it/sitoweb/simone.vagnoni3/en), a computer engineer and doctoral researcher in Law, Science and Technology at the University of Bologna and Artificial Intelligence at the Universidad Politécnica de Madrid, works at the intersection of computing, cognitive sciences and democracy. His background spans electronic voting systems, the analysis of brain activity and digital justice activism through Reclaim the Tech, converging in his research on e-participation and data-driven legislation.

{% gallery { "simple": false, "images": [{"path":"/media/captura-de-pantalla-2026-12-04-a-las-12.20.08.png","alt":"Martin Grandjean, Social Network Visualization (2016).","caption":"Martin Grandjean, Social Network Visualization (2016).","credits":"CC BY-SA 4.0."}] } %}

In this conversation with Olivier Schulbaum, drawing on his work on [deliberation knowledge graphs](https://doi.org/10.1007/978-3-032-02225-7_9), we explore how to connect citizens’ arguments with institutional decisions, preserve disagreement, recognise emotional and experiential knowledge through an intersectional lens, and build federated democratic infrastructures. The interview also addresses consent, neurorights and the challenge of designing artificial intelligence that strengthens people’s autonomy rather than capturing their attention.

## **From artificial intelligence to digital justice activism**

**Olivier Schulbaum: How did you find your way from computer science and artificial intelligence to deliberative democracy?**

**Simone Vagnoni:** I studied computer engineering and artificial intelligence because I was good at mathematics, curious about computers and unsure what I wanted to do. During my studies, I realised that these were very powerful tools that could be applied to almost any field. I also became interested in psychology, which I studied independently, and spent several years involved in activist movements, particularly in education.

We organised a festival called Reclaim the Tech, dedicated to digital, gender and social justice. It allowed me to combine my technical knowledge with what I had learned about cognition. One of the issues that concerned me most was what is now being defined as neurorights, the rights of the mind. For a long time, Big Tech companies have been able to do pretty much whatever they wanted when it came to collecting data and manipulation.

Financial penalties do not necessarily have a sufficient impact either. Given the millions these technological empires earn, paying a fine can become part of their calculations: if they can afford to pay it, they can afford to break the law.

{% quote %}If they can afford to pay the fine, they can afford to break the law.{% endquote %}

## **Knowledge graphs: building a democratic memory**

**Olivier Schulbaum: One of the promises of your knowledge graph is the ability to follow arguments across different institutional and civic spaces. What democratic problem are you trying to solve?**

**Simone Vagnoni:** The first question that emerged in this work, together with my supervisors, was about traceability and the legacy of participatory processes. A process gathers many contributions and forms of collective intelligence, which can also be conflicting. We can extract information from them and map it. If a law is to be legitimate, it must bear some relationship to what people want.

To do this, we first need the data. There is public information from European, international, national, regional and local institutions, as well as participatory processes run by different organisations. The problem is that it is scattered across different portals.

Through natural language processing, we can computationally trace semantics, arguments, their connections and who said what in the public forum. Making that information visible to everyone would be a way of strengthening democracy, at least in terms of traceability. This also has implications for monitoring lobbying activities.

At a greater level of complexity, we can try to assess the quality of argumentation, always bearing in mind the limitations of the theory, practice and technology. Some language models can identify with a degree of confidence whether an argument supports or challenges another. We have also worked on a system that helps recognise argumentative fallacies in digitised debates.

{% quote %}Making that information visible to everyone would be a way of strengthening democracy, at least in terms of traceability.{% endquote %}

## **From individual arguments to collective metacognition**

**Olivier Schulbaum: Could we connect debates in cities such as Rome and Barcelona, identify shared arguments and help civic groups recognise common positions and organise themselves?**

**Simone Vagnoni:** Yes. An interface that maps arguments and formalises them in a useful way can help citizens understand them and take action.

**Olivier Schulbaum: Could we also follow our own contributions, discover how they are reused and recognise whether they coincide with the interests of lobby groups we were unaware of?**

**Simone Vagnoni:** Many local platforms use pseudonymisation. The idea would be to recognise your contribution and see how far it travels while respecting privacy. We need to pay attention to the risk of a malicious actor using that data against you. But this already happens every day on social media.

We could give participants back the ability to understand where their argumentative or political position sits in the world. It would be a form of collective metacognition: knowing where we are and where we stand. The opposite is a kind of panopticon, where someone knows what everyone is doing while we ourselves have no access to that knowledge.

{% quote %}We could give participants back the ability to understand where their argumentative or political position sits in the world.{% endquote %}

{% gallery { "simple": false, "images": [{"path":"/media/captura-de-pantalla-2026-12-04-a-las-12.20.58.png","alt":"Willey Reveley, Plan del panóptico de Jeremy Bentham (1791). ","caption":"Willey Reveley, Plan del panóptico de Jeremy Bentham (1791). ","credits":"Reproducción: Plinio the elder (2020) [CC BY-SA 4.0.]"}] } %}

## **From an analytical tool to a federated democratic infrastructure**

**Olivier Schulbaum: The graph preserves not only decisions but also arguments and disagreements. Could it become a democratic infrastructure in its own right, where citizens could even debate its ontology — the categories and relationships through which knowledge is organised?**

**Simone Vagnoni:** My work demonstrates that it is possible to connect these data. Ontologies are generally managed collaboratively. In the long term, I am not the one who gets to decide what deliberation means. We are working on a standardisation initiative linked to the W3C to discuss semantic terms openly and traceably, as well as how to connect platforms dynamically.

My tool currently uses static data that I found on the web. In an interconnected democracy, platforms should communicate dynamically: when new data emerge, they could share them with other platforms. We are exploring how existing federation protocols, such as ActivityPub and AT Protocol, could be adapted to this context.

The important thing is that the infrastructure should not be centralised, but federated. Each institution could remain responsible for its data, although ownership would depend on the policies in each case. Different people and organisations in the civic technology field are converging around this idea of a democratic data space. The challenge is to connect the pieces. The data exist and people can participate, but when they see that their contributions have no effect, they eventually stop participating.

**Olivier Schulbaum: In our experience with Goteo and Decidim, we also think about federation through civic actions. Signing an initiative, contributing knowledge or funding legal action are different ways of exerting influence. We have explored how to connect platforms to support a person's political journey, for instance by moving from supporting an initiative to contributing financially to it.**

{% quote %}In the long term, I am not the one who gets to decide what deliberation means.{% endquote %}

## **Epistemic democracy and intersectionality: beyond arguments**

**Olivier Schulbaum: How do you understand epistemic democracy? Can democratic knowledge be reduced to arguments?**

**Simone Vagnoni:** No. Formalising arguments is only one part of it. From an epistemic perspective, the best arguments do not necessarily need majority support, although the question of how to assess their quality remains open.

Legitimising a decision and making it our own requires a process that goes beyond arguments. Deliberation helps because, by actively confronting our ideas and listening to other perspectives, we can make an argument our own even if it did not come from our own mouths.

The granularity of the contributions we collect also matters. Intersectionality needs to be present at different stages of democratic processes, including decisions about how the platform is designed and who facilitates the process. Every tool has its biases. We may need to combine virtual and physical tools to balance them.

Digital participation can help people with mobility difficulties or those who are more shy, but it can exclude people with less digital access or fewer digital skills. Anonymity can help people belonging to minorities or exposed to discrimination because of their identity express themselves, but it can also encourage online violence when someone feels they cannot be identified.

{% quote %}Intersectionality needs to be present at different stages of democratic processes, including decisions about how the platform is designed and who facilitates the process.{% endquote %}

## **Emotions and forms of knowledge that do not fit into a graph**

**Olivier Schulbaum: If most of the data we collect in an assembly are textual, do we risk privileging verbal, discursive or rational participation and making other forms of knowledge less visible?**

**Simone Vagnoni:** We can incorporate in-person deliberation through automatic transcription, but the graph remains text-based. We can add psychological analysis or analyse argumentative fallacies, but we are still in the realm of the verbal.

Emotions matter too. They are our ancestral compasses. Something may make me sad, and only afterwards am I able to rationalise it and put it into words. That requires a process for which our society has not adequately prepared us. We cannot expect everyone to formalise their thoughts rationally when we have not learned to connect our rationality with our emotional lives.

There is also democratic value in recognising collective patterns that are not always expressed directly through arguments. The more relevant information we can make visible and open to inspection by participants, the better the process can be, provided we respect our cognitive limitations. We need ways of translating that information and making it understandable across the whole spectrum of citizens, both rationally and emotionally.

**Olivier Schulbaum: Could we incorporate experiential, emotional or embodied knowledge alongside arguments? For example, through artistic representations of tensions in an assembly that allow participants to recognise and correct them.**

**Simone Vagnoni:** Yes. Think of children, for instance, who are largely excluded from democratic processes because they are assumed not to be sufficiently rational. There are symbolic ways of expressing needs that could help us reach more people and develop a more holistic understanding of problems and their solutions.

{% quote %}Emotions are our ancestral compasses.{% endquote %}

{% gallery { "simple": false, "images": [{"path":"/media/captura-de-pantalla-2026-12-04-a-las-12.22.11.png","alt":"Santiago Ramón y Cajal, Circuitos neuronales del hipocampo (1911). ","caption":"Santiago Ramón y Cajal, Circuitos neuronales del hipocampo (1911). ","credits":"Dominio público."}] } %}

## **Consent: knowing a society is not the same as enabling it to participate**

**Olivier Schulbaum: What are the implications of using artificial intelligence to make needs visible when they have not been explicitly expressed?**

**Simone Vagnoni:** I think artificial intelligence can help formalise that information. Unfortunately, some people are already doing this for private purposes. The question is how to make information of a collective nature publicly available in a collective way, rather than privatising it and hiding it for the benefit of a few.

But this raises the question of consent. In my work, I brought together data from public deliberations. I have heard researchers propose extracting data from platforms in much the same way as major social media companies do, but for democratic purposes: trying to capture the spirit of the times or particular collective needs.

That does not mean people's consent has been sought. Perhaps the information was never intended to leave the context in which it was expressed. It may even concern something that has not been expressed directly but has been inferred through data analysis. Taking it out of context without the consent of those who produced it requires us to reflect on what we mean by participation.

**Olivier Schulbaum: Active participation has a recognisable purpose. A person may want to participate in a local issue, but not necessarily a national one. In non-verbal forms of participation, obtaining that consent may be even more difficult.**

{% quote %}Taking it out of context without the consent of those who produced it requires us to reflect on what we mean by participation.{% endquote %}

{% gallery { "simple": false, "images": [{"path":"/media/captura-de-pantalla-2026-12-04-a-las-12.22.48.png","alt":"W. E. B. Du Bois, City and Rural Population. 1890 (c. 1900).","caption":"W. E. B. Du Bois, City and Rural Population. 1890 (c. 1900).","credits":" Library of Congress."}] } %}

## **Visualising deliberation: from words to relationships**

**Olivier Schulbaum: Have you experimented with less text-based visualisations that represent relationships and could potentially be discussed or co-created by citizens?**

**Simone Vagnoni:** We have submitted a more contextualised analysis to a conference. My graph has an initial bias: I included the data I found. In this other study, we used a specific context: consultations on the European Union's official Have Your Say platform and parliamentary debates. We wanted to map whether parliamentary debates change before and after consultations, in terms of the salience of topics, the vocabulary used and positions on particular arguments.

I see the world geometrically. I find it particularly interesting to transform words into geometric forms, using flow diagrams or clustering. Language models and other natural language processing techniques often represent linguistic elements as vectors in a multidimensional semantic space, placing those that are semantically similar closer together. We can use this for that kind of analysis.

{% quote %}I see the world geometrically. I find it particularly interesting to transform words into geometric forms.{% endquote %}

## **The right to preserve the memory of participation**

**Olivier Schulbaum: When deliberation becomes data, it can also become an object of control. In our experience with digital participation in Madrid, we have seen how certain initiatives lose visibility following changes in the political management of a platform. You do not need to alter the data itself: simply moving it within the interface is enough. How can we ensure that the record of our participation cannot be manipulated or erased?**

**Simone Vagnoni:** Distributed ledger technologies, such as blockchain, could help in that respect. But the accessibility of data and services also matters, as does the education needed to use them. It is an issue that does not receive enough attention.

It is very easy to put obstacles in the way of democracy. One idea that has stayed with me from my recent reading is that democracy requires an enormous amount of work. It is not the natural state of things: it requires a culture of safeguards, and applying those safeguards to ourselves is difficult.

{% quote %}Democracy requires an enormous amount of work. It is not the natural state of things: it requires a culture of safeguards.{% endquote %}

## **Artificial intelligence, young people and technological emancipation**

**Olivier Schulbaum: We work with young people on the effects of AI on their wellbeing, mental health and agency. What technical or ethical principles should guide the AI tools that reach teenagers?**

**Simone Vagnoni:** Safeguards for the human mind should apply to everyone, not just minors. Even I, who consider myself aware and introspective and have studied these issues, find myself opening a social media app without realising it and scrolling for an hour. It affects us all, although we need to pay particular attention to children.

It might be better to postpone some uses of technologies whose workings we do not yet understand sufficiently, before causing further harm. With social media, we have already experienced the consequences: we can try to repair them and legislate, but the damage has already been done.

When I design platforms, I want people to become emancipated. Like a psychotherapist who does not solve your problem for you but gives you the tools to solve it. Artificial intelligence, particularly generative AI, can solve a problem for you directly. But what matters in the long term is that you can stand on your own two feet and that the tool does not keep you captive.

Today, the opposite tends to happen: algorithms are designed to capture and retain attention because that makes economic sense. They draw on knowledge of psychology and cognition without paying the same attention to mental independence.

{% quote %}When I design platforms, I want people to become emancipated.{% endquote %}

## **The invisible mathematics of democracy and attention**

**Olivier Schulbaum: Mathematics underpins both voting systems and the algorithms that organise what we see on social media. How can we help young people understand the relationship between mathematics, artificial intelligence and democracy?**

**Simone Vagnoni:** Mathematics is part of how I see the world. Other people see it in a more narrative way. I remember reading an article about formalising Rousseau's collective will using vectors. A will that can be measured in a particular context can be represented geometrically; those vectors can be added together and analysed in a multidimensional space. It is complex, but it offers a way of thinking about how different contexts and dimensions are connected.

**Olivier Schulbaum: On social media, we receive images, opinions and narratives, but we do not see the mathematics organising that experience. Nor are we necessarily aware of how our actions feed those algorithmic relationships.**

**Simone Vagnoni:** The common thread between narratives, algorithms and scrolling is our brain, our *wetware*. Certain things attract us because of the way we are wired. Someone has formalised those patterns or extracted them from data. Algorithms can adjust themselves to maximise an objective function, which in many cases is getting us to spend more time doing something. The difficult part is counteracting that capture of attention and directing it towards something that serves us.

{% quote %}The difficult part is counteracting that capture of attention and directing it towards something that serves us.{% endquote %}
