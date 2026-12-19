<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/s6g4y4i-k.css';
import '../../css/n/nh8q5pdak.css';
import '../../css/o/oj57piy3w.css';
import '../../css/t/t1qu2gzjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s6g4y4i-k"/><path class="nh8q5pdak"/><path class="oj57piy3w"/><path class="t1qu2gzjq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ship-outline" {...props}></Icon>
