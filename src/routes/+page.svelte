<script>
  import { MessageSquareReply } from "lucide-svelte";
  import Link from "./link.svelte";
  import Share from "./share.svelte";
  import Song from "./song.svelte";
</script>

<div class="lg:mx-auto lg:w-[1024px] lg:p-10">
  <div class="jumbotron flex flex-col items-center">
    <div
      class="mt-auto w-full bg-slate-600/20 py-2 text-center backdrop-blur lg:rounded-2xl"
    >
      <h1 class="text-4xl font-thin sm:text-5xl md:text-6xl lg:text-7xl">
        The Síncopas
      </h1>
    </div>
  </div>

  <div class="flex flex-col items-center py-20">
    <div>Shad Sharma • Guitar &amp; Vocals</div>
    <div>Noah Smith • Reeds</div>
    <div>Niwako Sugimura • Violin</div>
    <div>Jesse Zhao • Keys</div>
    <Share />
  </div>

  <div class="lg:rounded-xl lg:border">
    <div class="flex flex-col items-center gap-4 lg:py-10">
      <h1 class="text-center text-4xl">Tango and Other Tangents</h1>
      <div class="text-center text-xl">
        <h2>Seattle, WA</h2>
        <h2>March 8, 2025 • 5:00pm</h2>
      </div>
      <Link href="https://forms.gle/P128FBTqCGfamZta8">
        <MessageSquareReply />
        RSVP
      </Link>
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
            items={[
              "Jimmy Kennedy, Nat Simon (1953)",
              "They Might Be Giants (1990)",
              "Pop",
            ]}
          />
          <h1 class="text-center">Intermission</h1>
        </div>
        <div
          class="w- m-4 flex min-w-80 max-w-80 flex-1 flex-col gap-4 rounded-lg border p-4"
        >
          <Song
            title="Bulgar (Freylakhs) No. 12"
            items={[
              "Sam Ash and his Club Society Orchestra",
              "Jack Kammen and William Scher (1934)",
              "Klezmer",
            ]}
          />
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
            items={[
              "Juan de Dios Filiberto (1918)",
              "Aníbal Troilo (1944)",
              "Tango",
            ]}
          />
          <Song
            title="Tengo Mil Novias"
            items={["Enrique Rodriguez (1939)", "Vals"]}
          />
          <Song
            title="Libertango"
            items={["Astor Piazzolla (1974)", "Tango"]}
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
    @media (min-width: 1024px) {
      border: 1px solid rgba(255, 255, 255, 1);
      border-radius: 1em;
    }
  }
</style>
