<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kg7g8dkpg.css';
import '../../css/z/zc6l52rnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kg7g8dkpg"/><path class="zc6l52rnt"/><path class="kg7g8dkpg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:torus-duotone" {...props}></Icon>
