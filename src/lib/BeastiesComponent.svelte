<script lang="ts">
  import { onMount } from 'svelte'

  let countdownText = 'Calculating...'
  let submitVisible = false
  let headerVisible = true
  let tlVisible = true
  let countdownDate: number

  function formatTime(days: number, hours: number, minutes: number, seconds: number): string {
    const daysText = days > 0 ? `${days}\u00A0${days === 1 ? 'day' : 'days'}` : ''
    const hoursText = hours > 0 ? `${hours}\u00A0${hours === 1 ? 'hour' : 'hours'}` : ''
    const minutesText = minutes > 0 ? `${minutes}\u00A0${minutes === 1 ? 'minute' : 'minutes'}` : ''
    const secondsText = seconds > 0 ? `${seconds}\u00A0${seconds === 1 ? 'second' : 'seconds'}` : ''
    return [daysText, hoursText, minutesText, secondsText].filter(Boolean).join(', ')
  }

  function updateCountdown() {
    const now = new Date().getTime()
    const timeLeft = countdownDate - now

    if (timeLeft <= 0) {
      // countdownText = 'Submissions are now closed! Stay tuned for voting soon!'
      countdownText = 'Voting has closed! Stay tuned for the Awards Show!'
      // countdownText = "Thank you for being there! We'll see you next year!"
      submitVisible = timeLeft > 0
      headerVisible = false
      tlVisible = false
      return
    }

    const days = Math.floor(timeLeft / (1000 * 60 * 60 * 24))
    const hours = Math.floor((timeLeft % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
    const minutes = Math.floor((timeLeft % (1000 * 60 * 60)) / (1000 * 60))
    const seconds = Math.floor((timeLeft % (1000 * 60)) / 1000)

    countdownText =
      days >= 1 ? formatTime(days, hours, minutes, 0) : formatTime(0, hours, minutes, seconds)

    submitVisible = true
    headerVisible = true
    tlVisible = true
  }

  onMount(() => {
    countdownDate = new Date('January 15, 2027 00:00:00 UTC').getTime()
    updateCountdown()

    const countdownInterval = setInterval(() => {
      updateCountdown()
      if (new Date().getTime() > countdownDate) {
        clearInterval(countdownInterval)
      }
    }, 1000)

    return () => clearInterval(countdownInterval)
  })
</script>

<div class="beasties-banner">
  <div class="container">
    <div class="left-side-beasties-banner">
      <img src="/beastie-trophy.png" alt="Beasties Trophy" />
    </div>
    <div class="right-side-beasties-banner">
      <h1>Beasties are Coming</h1>
      <p class="BeastiesTimerContainer" id="BeastiesTimer">
        {#if headerVisible}
          <div class="header">Voting is Now Open!</div>
        {/if}
        {#if tlVisible}
          <!--
          <span class="tl">Time left to submit maps:&nbsp;</span>
          -->
          <span class="tl">Time left to vote: </span>
        {/if}
        <span id="countdown">{countdownText}</span>
      </p>

      <!-- Bring back during submission period
      {#if tlVisible}
        <i style="margin-top: 0.25rem;">*Map eligibility cutoff: November 30, 2026</i>
      {/if}
      -->

      <div class="cta-row">
        <div class="submit {submitVisible ? '' : 'hidden'}">
          <a href="https://mappingawards.saeraphinx.dev/" target="_blank" class="button-link"
            >Vote!</a
          >
        </div>
        <a href="/posts/the-beasties-2026-nominees" rel="external" class="text-link"
          >2026 Nominees</a
        >
        <span class="separater"> | </span>
        <a
          href="https://fancy-heath-653.notion.site/2026-The-Beasties-984c696bffca82388e3e019451afd837"
          class="text-link">もっと読む</a
        >
      </div>
    </div>
  </div>
</div>

<style lang="scss">
  @import 'src/scss/variables';

  .beasties-banner {
    position: relative;
    display: flex;
    width: 100%;
    justify-content: center;
    text-align: center;
    align-items: center;
    overflow: hidden;
    border-radius: 12px;
    margin-bottom: -1rem;
    margin-top: 1.5rem;
    box-shadow: 0px 3px 3px black;

    h1 {
      font-size: 2.5rem;
    }

    @media (max-width: 556px) {
      h1 {
        font-size: 1.5rem;
      }
    }
  }
  .beasties-banner::before {
    content: '';
    position: absolute;
    width: 100%;
    height: 100%;
    background: url('/2026_background.png') no-repeat center;
    background-size: cover;
    filter: brightness(120%) blur(5px);
    z-index: -1;
  }

  .container {
    display: flex;
    flex-direction: row;
    align-items: center;
    padding: 1rem 0;
    @media (max-width: 486px) {
      padding: 1rem 0.5rem;
    }
  }

  .BeastiesTimerContainer {
    font-size: 1.2rem;
    font-weight: bold;
  }

  .header {
    color: #e95d4e;
    font-size: 1.5rem;
    @media (max-width: 730px) {
      font-size: 1.25rem;
    }
  }

  .left-side-beasties-banner {
    display: flex;
    align-items: center;
    margin-right: 1rem;
    img {
      height: 10rem;
    }
    @media (max-width: 730px) {
      display: none;
    }
  }

  .right-side-beasties-banner {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-width: 550px;
    @media (max-width: 730px) {
      min-width: unset;
    }
  }

  .cta-row {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    align-items: center;
    text-align: center;
    justify-content: center;
    margin-top: 0.5rem;

    .submit {
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .submit.hidden {
      display: none;
    }

    .button-link {
      gap: 1rem;
      font-size: 1rem;
      padding: 0.5rem 1rem;
      background-color: #b73425;
      border-radius: $rounding-small;
      text-decoration: none;
      transition: background-color 0.3s;
      &:hover {
        background-color: #792117;
      }
    }
    a {
      color: white;
      font-weight: bold;
    }
  }
</style>
