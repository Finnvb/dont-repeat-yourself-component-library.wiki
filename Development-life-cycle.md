# 🔍 Analyseren
We hebben gezamenlijk gekeken hoe we een component library moesten maken voor de Ilojo Bar. Hoe we dit hebben aangepakt is door de stappen te volgen die in de opdrachtbeschrijving staan. Door deze stappen te volgen hebben we de algemene structuur die nodig is voor een component library opgezet. Dit is wat we als team hebben gedaan. Verder hebben we individueel gewerkt aan het bouwen van componenten. Zodra we een component af hadden werd die in de component library gezet.

Een van de [user stories](https://github.com/fdnd-agency/ilojo-bar/issues) was om als gebruiker verhalen toe te kunnen voegen aan de website. Om zo bij te dragen aan de historie van het gebouw. Daarom heb ik besloten om een [Form component](https://github.com/Finnvb/dont-repeat-yourself-component-building-block/wiki) te maken voor de component library. In deze deeltaak heb ik de DLC gedocumenteerd.

# 🖌 Ontwerpen
Bij deze opdracht heb ik geen schetsen gemaakt van de Ilojo Bar website. Wel heb ik dat gedaan in de `building block` [deeltaak](https://github.com/Finnvb/dont-repeat-yourself-component-building-block/wiki) waarin ik een form component heb gemaakt. In de Wiki vind je verschillende variaties aan schetsen (papier en Figma) die ik heb gemaakt. Met behulp van een Morphological chart ben ik tot deze verschillende variaties gekomen.

# 🔨 Bouwen
Voor deze opdracht heb ik de meeste tijd besteed aan de bouwfase. Met behulp van de Ilojo Bar component library heb ik weer een website gemaakt voor de Ilojo Bar. Het eerste wat ik heb gedaan is mijn code van een eerdere sprint overgenomen en de desbetreffende packages geïnstalleerd. Vervolgens heb ik de [component library](https://www.npmjs.com/package/ilojo-bar-components) geïnstalleerd door `npm install ilojo-bar-components` in te voeren in de terminal. Daarna heb ik verschillende componenten gebruikt uit deze library zoals de header, footer, clock etc. om de pagina's te bouwen. Het gebruiken van deze components vond ik vrij gemakkelijk. Bovenin in je script importeer je ze en in je HTML roep je ze aan en vul je de props in van het component.

```
        import Clock from 'ilojo-bar-components/components/Clock.svelte';
	import StoryPlateBtn from 'ilojo-bar-components/components/StoryPlateBtn.svelte';
	import SmallFooter from 'ilojo-bar-components/components/SmallFooter.svelte';
```

```
<section>
		<div>
		<StoryPlateBtn
			storyPlateImage={'goldplate.png'}
			storyLink={'overview'}
			storyLinkText={'Discover Stories'}
			color={'#593a08'}
			height={'7rem'}
		/>

		<StoryPlateBtn
		storyPlateImage={'goldplate2.png'}
		storyLink={'form'}
		storyLinkText={'Create Story'}
		color={'#101010'}
		height={'5rem'}
	/>
	</div>

		<img src="cdf-1950s.png" alt="Ilojo-bar" />

		<Clock />
</section>
```

Om mijn form component te laten zien heb ik een aparte pagina gemaakt met daarin de form. Op de homepagina kun je naar de form door op create story te klikken. Voor nu werkt de form niet, er wordt nog geen post request gestuurd.

# 📦 Integreren
Voor het online zetten van de website heb ik gebruik gemaakt van Vercel. Het proces vond ik heel soepel gaan. Met een paar kliks staat je site online. Je importeert je git repository van github, drukt op build, hoopt dat er geen errors zijn en het staat online. Wat ook een fijne feature van Vercel is als je nieuwe code pusht naar main op github wordt de nieuwste versie automatisch gepubliceerd.

# 🖥️ Testen 
Ik heb niet veel tijd besteed aan de testfase. Ik ben voornamelijk bezig geweest met het werkend krijgen van de componenten. Kijken of de juiste props worden meegegeven aan de componenten, kijken of de layout klopt op mobiel etc.