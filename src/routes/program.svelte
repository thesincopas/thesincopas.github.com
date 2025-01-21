<script lang="ts">
  import Detail from "./detail.svelte";
  import Setlist from "./setlist.svelte";
  import Song from "./song.svelte";
</script>

<div>
  <h1 class="text-center text-xl">Program</h1>
  <div class="flex flex-wrap place-content-center">
    <Setlist>
      <Song title="La Yumba">
        <Detail>Osvaldo Pugliese (1946)</Detail>
        <Detail>Tango</Detail>
      </Song>
      <Song title="Romance de Barrio">
        <Detail>Aníbal Troilo (1947)</Detail>
        <Detail>Vals</Detail>
      </Song>
      <Song title="Arrabalera">
        <Detail>Sebastián Piana (1950)</Detail>
        <Detail>Sexteto Milonguero (2014)</Detail>
        <Detail>Milonga</Detail>
      </Song>
      <Song title="Zelda Tango">
        <Detail>Koji Kondo (1986)</Detail>
        <Detail>Shad Sharma (adaptation)</Detail>
        <Detail>Tango</Detail>
      </Song>
      <Song title="Vals of Kass">
        <Detail>Yasuaki Iwata (2017)</Detail>
        <Detail>Shad Sharma (adaptation)</Detail>
        <Detail>Vals</Detail>
      </Song>
      <Song title="Tal Tal Tango">
        <Detail>Ryo Nagamatsu (2019)</Detail>
        <Detail>Shad Sharma (adaptation)</Detail>
        <Detail>Milonga</Detail>
      </Song>
      <Song title="Shusheta">
        <Detail>Angel D'Agostino (1945)</Detail>
        <Detail>Tango</Detail>
      </Song>
      <Song title="Istanbul (Not Constantinople)">
        <Detail>Jimmy Kennedy, Nat Simon (1953)</Detail>
        <Detail>They Might Be Giants (1990)</Detail>
        <Detail>Pop</Detail>
      </Song>
    </Setlist>
    <Setlist>
      <Song title="Bulgar (Freylakhs) No. 12">
        <Detail>Sam Ash and his Club Society Orchestra</Detail>
        <Detail>Jack Kammen and William Scher (1934)</Detail>
        <Detail>Klezmer</Detail>
      </Song>
      <Song title="Mil Pasos">
        <Detail>Soha (2014)</Detail>
        <Detail>Milonga</Detail>
      </Song>
      <Song title="Tigre Viejo">
        <Detail>Osvaldo Fresedo (1934)</Detail>
        <Detail>Tango</Detail>
      </Song>
      <Song title="When the Night Feels my Song">
        <Detail>Bedouin Soundclash (2004)</Detail>
        <Detail>Pop</Detail>
      </Song>
      <Song title="Humillacion">
        <Detail>Rudolfo Biagi (1941)</Detail>
        <Detail>Tango</Detail>
      </Song>
      <Song title="Quejas de Bandoneon">
        <Detail>Juan de Dios Filiberto (1918)</Detail>
        <Detail>Aníbal Troilo (1944)</Detail>
        <Detail>Tango</Detail>
      </Song>
      <Song title="Tengo Mil Novias">
        <Detail>Enrique Rodriguez (1939)</Detail>
        <Detail>Vals</Detail>
      </Song>
      <Song title="Libertango">
        <Detail>Astor Piazzolla (1974)</Detail>
        <Detail>Tango</Detail>
      </Song>
    </Setlist>
  </div>
</div>
