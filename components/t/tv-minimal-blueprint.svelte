<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/d/dkoum5bge.css';
import '../../css/k/kmiujqb1l.css';
import '../../css/b/bt-3ibcxk.css';
import '../../css/t/t0c6ldplu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="dkoum5bge wm-deco"/><path class="kmiujqb1l wm-deco"/><path class="bt-3ibcxk wm-k"/><path class="t0c6ldplu wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tv-minimal-blueprint" {...props}></Icon>
