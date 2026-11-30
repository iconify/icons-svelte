<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xmuszsdwz.css';
import '../../css/i/igxlpbbjn.css';
import '../../css/l/lqi6ipb5n.css';
import '../../css/e/eve8l7bol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xmuszsdwz"/><path class="igxlpbbjn"/><path class="xmuszsdwz"/><path class="lqi6ipb5n"/><path class="eve8l7bol"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cheese-duotone" {...props}></Icon>
