<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dpx4d2bdm.css';
import '../../css/j/jg2ickbwv.css';
import '../../css/v/v__t8qb8f.css';
import '../../css/j/jsfehbcnp.css';
import '../../css/c/c5qq8abpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dpx4d2bdm"/><path class="jg2ickbwv"/><path class="v__t8qb8f"/><path class="jsfehbcnp"/><path class="c5qq8abpg"/><path class="jg2ickbwv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:metronome-duotone" {...props}></Icon>
