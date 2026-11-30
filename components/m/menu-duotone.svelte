<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b97uhpbza.css';
import '../../css/x/xu9qj4bou.css';
import '../../css/c/cvn06sb0m.css';
import '../../css/b/b3s4djbny.css';
import '../../css/s/sxlwlmkmh.css';
import '../../css/h/hc7fbd-jo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b97uhpbza"/><path class="xu9qj4bou"/><path class="cvn06sb0m"/><path class="b3s4djbny"/><path class="sxlwlmkmh"/><path class="hc7fbd-jo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:menu-duotone" {...props}></Icon>
