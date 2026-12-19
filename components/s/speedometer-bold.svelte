<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uys4n6buq.css';
import '../../css/k/ki6492bqd.css';
import '../../css/a/a56qm63ju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uys4n6buq"/><path class="ki6492bqd"/><path class="a56qm63ju"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:speedometer-bold" {...props}></Icon>
