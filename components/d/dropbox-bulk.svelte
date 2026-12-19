<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xf8untbbw.css';
import '../../css/w/w3m15lbef.css';
import '../../css/v/vgoerve2d.css';
import '../../css/f/fum0f7q2x.css';
import '../../css/g/g6fymmb6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xf8untbbw"/><path class="w3m15lbef"/><path class="vgoerve2d"/><path class="fum0f7q2x"/><path class="g6fymmb6f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dropbox-bulk" {...props}></Icon>
