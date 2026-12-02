<script>
  import { CalendarPlus, MessageSquareReply } from "@lucide/svelte";
  import Link from "./link.svelte";
  import Program from "./program.svelte";
  import Share from "./share.svelte";
</script>

<div class="lg:mx-auto lg:w-[1024px] lg:p-10">
  <div class="jumbotron flex flex-col items-center">
    <div
      class="mt-auto w-full bg-slate-600/20 py-2 text-center backdrop-blur-sm lg:rounded-2xl"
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
      <div class="my-2 flex gap-2">
        <Link href="https://forms.gle/P128FBTqCGfamZta8">
          <MessageSquareReply size={16} />
          RSVP
        </Link>
        <Link
          target="_blank"
          href="https://calendar.google.com/calendar/u/0/r/eventedit?text=Tango+and+Other+Tangents+with+The+Síncopas&details=https://thesincopas.com&dates=20250308T170000/20250308T200000&ctz=America/Los_Angeles"
        >
          <CalendarPlus size={16} />
          Add to Google Calendar
        </Link>
      </div>
      <Program />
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
