<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a7d7mhb_u.css';
import '../../css/g/ge4-jp9_l.css';
import '../../css/s/smjj432tj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a7d7mhb_u"/><path class="ge4-jp9_l"/><path class="smjj432tj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lock-outline" {...props}></Icon>
