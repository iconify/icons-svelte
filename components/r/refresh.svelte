<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/i/ipiih6brt.css';
import '../../css/r/rdywmtbvj.css';
import '../../css/w/wegbnabgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="ipiih6brt wm-k"/><path class="rdywmtbvj wm-a"/><path class="wegbnabgq wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:refresh" {...props}></Icon>
