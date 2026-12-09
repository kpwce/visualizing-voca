<script>
  let borderlandsText = 'Try to categorize the "borderlands" tag.';

  function showUSLocationsText() {
    borderlandsText = 'You chose: U.S. locations. Are borderlands within the U.S. border?';
  }

  function showWorldLocationsText() {
    borderlandsText = 'You chose: World locations. Are borderlands specific points on a map?';
  }

  function showIdentityText() {
    borderlandsText = 'You chose: Identity. Are borderlands primarily cultural?';
  }
  function showPoliticsText() {
    borderlandsText = 'You chose: Politics. Do borderlands exist only within a political system?';
  }
  function showCommunityText() {
    borderlandsText = 'You chose: Community. Can you define a borderlands community?';
  }
  function showNewCategory() {
    borderlandsText = 'You chose: New Category. How will you categorize borderlands?';
  }
</script>

<div class="borderlands-content">

  <p id="borderlands-text">{borderlandsText}</p>

  <button class="borderlands-button" on:click={showUSLocationsText}>
    Locations: United States
  </button>
  <button class="borderlands-button" on:click={showWorldLocationsText}>
    Locations: World
  </button>
  <button class="borderlands-button" on:click={showIdentityText}>
    Identity
  </button>
  <button class="borderlands-button" on:click={showPoliticsText}>
    Politics
  </button>
  <button class="borderlands-button" on:click={showCommunityText}>
   Community
  </button>
  <button class="borderlands-button" on:click={showNewCategory}>
    New Category
  </button>

</div>

<style>
    button {
        color: black;
        background-color:rgb(121, 163, 222);
        font-weight: bold;
        border-style: none;
        padding: 20px;
        margin: 10px;
        border-radius: 5px;

    }

    button:hover {
        background-color: rgb(170, 192, 224);
    }

    #borderlands-text {
        padding: 10px;
        border-color: black;
        border-style: dashed;
        border-radius: 2px;
    }
</style>