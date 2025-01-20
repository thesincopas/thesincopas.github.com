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

  <div class="glass flex flex-col items-center gap-4 py-10">
    <h1 class="text-4xl">Tango and Other Tangents</h1>
    <div class="text-center text-xl">
      <h2>March 8, 2025</h2>
      <h2>5:00pm</h2>
    </div>
    <a
      class="my-4 rounded border bg-slate-700 px-4 py-2 text-2xl"
      href="https://forms.gle/P128FBTqCGfamZta8"
    >
      RSVP
    </a>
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
      border: 1px solid rgba(255, 255, 255, 0.5);
      border-radius: 1em;
    }
  }
</style>
