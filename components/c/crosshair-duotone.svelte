<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n1xnc4fyw.css';
import '../../css/h/h37vhqbzv.css';
import '../../css/z/zmg8rgt0u.css';
import '../../css/s/sctnqwbev.css';
import '../../css/l/ln8ap80rn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n1xnc4fyw"/><path class="n1xnc4fyw"/><path class="h37vhqbzv"/><path class="zmg8rgt0u"/><path class="sctnqwbev"/><path class="ln8ap80rn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:crosshair-duotone" {...props}></Icon>
