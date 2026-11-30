<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b0xnp5bfg.css';
import '../../css/j/jwv7csbug.css';
import '../../css/m/m12ieqboz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b0xnp5bfg"/><path class="jwv7csbug"/><path class="m12ieqboz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wallet-minimal-filled" {...props}></Icon>
