<!--
@component
This is your page!
-->
<script>
  // Import all the news furniture components
  import ArticleHeader from '$lib/components/ArticleHeader.svelte';
  import ArticleBody from '$lib/components/ArticleBody.svelte';
  import Image from '$lib/components/Image.svelte';
  import RelatedLinks from '$lib/components/RelatedLinks.svelte';
  import DecisionTree from '$lib/components/DecisionTree.svelte';

  // Article metadata
  let headline = 'Self-driving cars wildly unpopular in New York, poll finds';
  let byline = 'Stephen Nessen / Gothamist';
  let pubDate = '2026-02-10';
  let pubNote = 'Originally published by Gothamist';

  // Related stories
  const relatedStories = [
    { headline: 'How America\'s top news organizations escape rigid publishing systems to design beautiful data-driven stories on deadline.', href: 'https://palewi.re/docs/coding-the-news/' },
    { headline: 'How to install, configure and use Visual Studio Code, GitHub and Copilot', href: 'https://palewi.re/docs/coding-the-news/scripts/week-1/' },
    { headline: "How to publish a website with Node.JS and GitHub Actions", href:"https://palewi.re/docs/coding-the-news/scripts/week-2/"},
  ];
</script>

<!-- This sets the page title in the browser tab -->
<svelte:head>
  <title>{headline} | NYCity News Service</title>
  <meta name="description" content="At the Craig Newmark Graduate School of Journalism at the City University of New York, change is in our DNA. That comes of being born in 2006, as the digital revolution was transforming our profession in ways none of us could have imagined." />
</svelte:head>

<!-- Your page content goes here -->
<div class="container">
  
  <!-- Article Header: Headline, byline, and publication date -->
  <ArticleHeader
    {headline}
    {byline}
    {pubDate}
    {pubNote}
  />

  <!-- Lead Image: Animated gif of students at the journalism school -->
  <Image
    src="gothamist_waymo_LiamQuigley.png"
    alt="A Waymo car in Manhattan."
    caption="New Yorkers aren't so hot on Waymo, a self-driving taxi service."
    credit="Liam Quigley / Gothamist"
  />

  <!-- Article Body: The main story text with proper typography -->
  <ArticleBody>
    <p>
     New Yorkers are saying no way to the type of driverless taxis operated by the company Waymo.
    </p>
    <p>
      A majority of New Yorkers asked in a recent poll said they oppose the driverless robot cars over concerns about lost jobs for drivers, as well as the taxis' ability to drive in bad weather on the city’s chaotic streets. The poll, published on Monday, was conducted by the Siena Research Institute on behalf of the Black Car Fund, a not-for-profit company that provides workers’ compensation insurance to for-hire drivers.
    </p>
    <p>
      The poll surveyed 802 registered New York state residents in late January. Nearly 60% said they would feel unsafe riding in a car without a person driving. Roughly 25% of New York City residents supported the use of autonomous vehicles in the five boroughs.
    </p>
    <p>
      The poll’s release came after Gov. Kathy Hochul announced plans to introduce legislation this year that would allow autonomous vehicles to be tested outside of New York City.
    </p>
    <p>
      “This initiative builds on years of successful testing demonstrations across the state and reflects growing evidence that autonomous vehicles can improve road safety and transportation options when introduced thoughtfully,” she wrote in her State of the State book.
    </p>
    <p>
      Last August, then-New York City Mayor Eric Adams allowed Waymo to test eight vehicles on city streets, with the requirement that there be a driver behind the wheel. They're currently banned from picking up passengers. Adams extended the pilot through the end of March, toward the end of his term.
    </p>
    <p>
      Mayor Zohran Mamdani declined to opine on Hochul’s plan to expand the autonomous vehicle pilot when asked about the proposal last month while announcing his nominee for a new Taxi and Limousine Commissioner at LaGuardia Airport.
    </p>
    <p>
      “I take the arrival of autonomous vehicles very seriously, and we'll always make sure that our policy and our decision-making is focused on the drivers who are here alongside me, in front of me, behind me, to keep our city moving,” Mamdani said.
    </p>
    <p>
      Waymo currently operates self-driving taxi services in cities like Los Angeles, San Francisco, Austin, Phoenix, Atlanta and Miami.
    </p>
    <p>
      The company reports it provides 400,000 rides each week, “with a safety record that shows a tenfold reduction in serious injury or worse crashes compared to drivers where we operate,” Waymo spokesperson Ethan Teicher wrote in an email. “Paired with New York's investments in congestion management, slower speeds, and stronger enforcement, Waymo will make transportation in New York easier, safer, and more accessible."
    </p>
    <p>
      The prospect of Waymo entering the city has drawn protest from disability advocates, who note robots cannot help people with wheelchairs into cars, as well as taxi and for-hire vehicle drivers who see the technology as an existential threat to their livelihoods.
    </p>
    <p>
      Beyond the polling, other New Yorkers aren’t ready for Waymo to enter the market.
    </p>
    <p>
      “The only ones that are really interested in having robots take over human jobs are trillionaires who are also looking to conquer another planet because they can't get away from us fast enough,” said Bhairavi Desai, head of New York Taxi Workers Alliance. “Ordinary people understand the threat of autonomous vehicles and AI, both in terms of job loss and what it means as a society to have industries that no longer value human beings.”
    </p>
  </ArticleBody>

  <DecisionTree />

  <!-- Related Stories: Links to other articles -->
  <RelatedLinks
    title="Related Stories"
    links={relatedStories}
  />

</div>

<style>
  /* Styles here only apply to this page */
  .container {
    padding: var(--spacing-lg) var(--spacing-md);
  }
</style>