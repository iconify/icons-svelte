<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/m/mw9rpgbpv.css';
import '../../css/b/bgf0p5bok.css';
import '../../css/g/g32ieslwg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="mw9rpgbpv wm-shadow"/><path class="bgf0p5bok wm-shadow"/><path class="g32ieslwg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:person-dancing" {...props}></Icon>
