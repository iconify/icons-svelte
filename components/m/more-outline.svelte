<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l0a5eobfg.css';
import '../../css/x/xqcq8fb8n.css';
import '../../css/a/aby2gllyw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l0a5eobfg"/><path class="xqcq8fb8n"/><path class="aby2gllyw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-outline" {...props}></Icon>
