<script>
  import Song from "./song.svelte";
</script>

<div class="lg:mx-auto lg:w-[1024px] lg:p-10">
  <div class="jumbotron flex flex-col items-center">
    <h1 class="mt-auto pb-2 text-6xl sm:text-7xl md:text-8xl lg:text-9xl">
      The Síncopas
    </h1>
  </div>
  <div class="flex flex-col items-center py-20">
    <p>Shad Sharma • Guitar &amp; Vocals</p>
    <p>Noah Smith • Reeds</p>
    <p>Niwako Sugimura • Violin</p>
    <p>Jesse Zhao • Keys</p>
  </div>

  <div class="glass">
    <div class="flex flex-col items-center gap-4 py-10">
      <h1 class="text-center text-4xl">Tango and Other Tangents</h1>
      <div class="text-center text-xl">
        <h2>March 8, 2025</h2>
        <h2>5:00pm</h2>
      </div>
      <a
        class="my-4 rounded border bg-sky-700 px-4 py-2 text-2xl transition-all hover:bg-sky-600 active:scale-95"
        href="https://forms.gle/P128FBTqCGfamZta8"
      >
        RSVP
      </a>

      <h1 class="text-xl">Program</h1>
      <div class="flex flex-wrap place-content-center">
        <div
          class="m-4 flex w-80 min-w-80 max-w-80 flex-1 flex-col gap-4 rounded-lg border p-4"
        >
          <Song title="La Yumba" items={["Osvaldo Pugliese (1946)", "Tango"]} />
          <Song
            title="Romance de Barrio"
            items={["Aníbal Troilo (1947)", "Vals"]}
          />
          <Song
            title="Arrabalera"
            items={[
              "Sebastián Piana (1950)",
              "Sexteto Milonguero (2014)",
              "Milonga",
            ]}
          />
          <Song
            title="Zelda Tango"
            items={["Koji Kondo (1986)", "Shad Sharma (adaptation)", "Tango"]}
          />
          <Song
            title="Vals of Kass"
            items={["Yasuaki Iwata (2017)", "Shad Sharma (adaptation)", "Vals"]}
          />
          <Song
            title="Tal Tal Tango"
            items={[
              "Ryo Nagamatsu (2019)",
              "Shad Sharma (adaptation)",
              "Milonga",
            ]}
          />
          <Song title="Shusheta" items={["Angel D'Agostino (1945)", "Tango"]} />
          <Song
            title="Istanbul (Not Constantinople)"
            items={["They Might Be Giants (1990)", "Pop"]}
          />
          <h1 class="text-center">Intermission</h1>
        </div>
        <div
          class="m-4 flex w-80 min-w-80 max-w-80 flex-1 flex-col gap-4 rounded-lg border p-4"
        >
          <Song title="Happy Nign" items={["Traditional", "Klezmer"]} />
          <Song title="Mil Pasos" items={["Soha (2014)", "Milonga"]} />
          <Song
            title="Tigre Viejo"
            items={["Osvaldo Fresedo (1934)", "Tango"]}
          />
          <Song
            title="When the Night Feels my Song"
            items={["Bedouin Soundclash (2004)", "Pop"]}
          />
          <Song title="Humillacion" items={["Rudolfo Biagi (1941)", "Tango"]} />
          <Song
            title="Quejas de Bandoneon"
            items={["Aníbal Troilo (1974)", "Tango"]}
          />
          <Song
            title="Tengo Mil Novias"
            items={["Enrique Rodriguez (1939)", "Vals"]}
          />
          <Song
            title="Libertango"
            items={["Astor Piazzolla (1990)", "Tango"]}
          />
        </div>
      </div>
    </div>
  </div>
</div>

<style>
  :global body {
    color: white;
  }

  h1 {
    text-shadow: 1.2px 1.2px 0 rgba(0, 0, 0, 0.8);
  }

  .jumbotron {
    background-image: url("/members.jpg");
    box-shadow: 0 0 100px 20px hsl(0, 0%, 100%);
    background-size: cover;
    aspect-ratio: 16 / 9;
    width: 100%;
    text-shadow:
      1.2px 1.2px 5px rgba(0, 0, 0, 0.8),
      1.2px -1.2px 5px rgba(0, 0, 0, 0.8),
      -1.2px 1.2px 5px rgba(0, 0, 0, 0.8),
      -1.2px -1.2px 5px rgba(0, 0, 0, 0.8);
    @media (min-width: 1024px) {
      border: 0.5em solid rgba(255, 255, 255, 0.25);
      border-radius: 1em;
    }
  }

  .glass {
    backdrop-filter: blur(6px);
    box-shadow: 0 0 100px 20px hsl(0, 0%, 100%);
    z-index: 1;
    @media (min-width: 1024px) {
      border: 1px solid rgba(255, 255, 255, 1);
      border-radius: 1em;
    }
  }
</style>
