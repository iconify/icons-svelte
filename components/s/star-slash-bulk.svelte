<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w4oa563aj.css';
import '../../css/n/nf4gb9vav.css';
import '../../css/s/syvq9ibwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w4oa563aj"/><path class="nf4gb9vav"/><path class="syvq9ibwu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-slash-bulk" {...props}></Icon>
