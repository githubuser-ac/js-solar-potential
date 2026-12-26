<!--
 Copyright 2023 Google LLC

 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

      https://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
 -->

<script lang="ts">
  /* global google */

  import { onMount } from 'svelte';

  export let location: google.maps.LatLng | undefined;

  export let placesLibrary: google.maps.PlacesLibrary;
  export let map: google.maps.Map;
  export let initialValue = '';
  export let zoom = 19;

  let container: HTMLDivElement;
  let error = '';

  onMount(() => {
    const autocomplete = new placesLibrary.PlaceAutocompleteElement({
      placeholder: 'Search an address',
      value: initialValue,
    });
    autocomplete.style.width = '100%';
    container.appendChild(autocomplete);
    let selection = 0;

    const onSelect = async (event: Event) => {
      const currentSelection = ++selection;
      error = '';
      try {
        const place = (
          event as google.maps.places.PlacePredictionSelectEvent
        ).placePrediction.toPlace();
        await place.fetchFields({ fields: ['location'] });
        if (currentSelection !== selection) return;
        if (!place.location) {
          error = 'No location was found for this address. Try another suggestion.';
          return;
        }
        map.setCenter(place.location);
        map.setZoom(zoom);
        location = place.location;
      } catch {
        if (currentSelection === selection) {
          error = 'Unable to load this address. Check your API key and Places API (New) access.';
        }
      }
    };

    const onError = () => {
      error = 'Address search was denied. Check your API key and Places API (New) access.';
    };
    autocomplete.addEventListener('gmp-select', onSelect);
    autocomplete.addEventListener('gmp-error', onError);

    return () => {
      selection++;
      autocomplete.removeEventListener('gmp-select', onSelect);
      autocomplete.removeEventListener('gmp-error', onError);
      autocomplete.remove();
    };
  });
</script>

<div bind:this={container} />
{#if error}
  <p role="alert">{error}</p>
{/if}
