<script>
  let borderlandsText = 'Try to categorize the "borderlands" tag.';

  function showUSLocationsText() {
    borderlandsText = 'Clicked US Locations';
  }

  function showWorldLocationsText() {
    borderlandsText = 'Clicked World Locations';
  }

  function showIdentityText() {
    borderlandsText = 'Clicked Identity';
  }
  function showPoliticsText() {
    borderlandsText = 'Clicked Politics';
  }
  function showCommunityText() {
    borderlandsText = 'Clicked Community';
  }
  function showNewCategory() {
    borderlandsText = 'Clicked None of the above';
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