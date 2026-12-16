<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kjv363bxm.css';
import '../../css/h/h6w0pn-aw.css';
import '../../css/n/norh3vttk.css';
import '../../css/r/rwka16bzg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kjv363bxm wm-k"/><path class="h6w0pn-aw wm-a"/><path class="norh3vttk wm-k"/><path class="rwka16bzg wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hockey-duo" {...props}></Icon>
