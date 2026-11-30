<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f2gmbjo6e.css';
import '../../css/b/bvz1o6bnn.css';
import '../../css/v/vk8fbtbvl.css';
import '../../css/s/sicawfb-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f2gmbjo6e"/><path class="bvz1o6bnn"/><path class="vk8fbtbvl"/><path class="sicawfb-i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:terminal-duotone" {...props}></Icon>
