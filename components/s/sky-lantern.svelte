<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qvx7h2bge.css';
import '../../css/o/oonh-2pes.css';
import '../../css/p/pnvy799nu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qvx7h2bge wm-k"/><path class="oonh-2pes wm-a"/><path class="pnvy799nu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sky-lantern" {...props}></Icon>
