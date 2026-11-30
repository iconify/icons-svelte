<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/o/og5_9h0jm.css';
import '../../css/u/unkbp9bdu.css';
import '../../css/k/kj-obfgou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="og5_9h0jm"/><path class="unkbp9bdu"/><path class="kj-obfgou"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lamp-floor-duotone" {...props}></Icon>
