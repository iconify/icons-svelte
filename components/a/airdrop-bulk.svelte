<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vrlh4gbvj.css';
import '../../css/w/w2ypo-s-g.css';
import '../../css/f/fp7zp4u9l.css';
import '../../css/j/j2yjfnjgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vrlh4gbvj"/><path class="w2ypo-s-g"/><path class="fp7zp4u9l"/><path class="j2yjfnjgd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airdrop-bulk" {...props}></Icon>
