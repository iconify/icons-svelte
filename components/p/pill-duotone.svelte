<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pk3n2lbmz.css';
import '../../css/g/ga9xkbieh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pk3n2lbmz"/><path class="pk3n2lbmz"/><path class="ga9xkbieh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pill-duotone" {...props}></Icon>
