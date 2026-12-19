<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/s37qc2b5i.css';
import '../../css/x/xbykggbda.css';
import '../../css/e/e4huvq9ck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s37qc2b5i"/><path class="xbykggbda"/><path class="e4huvq9ck"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-slash-bold" {...props}></Icon>
