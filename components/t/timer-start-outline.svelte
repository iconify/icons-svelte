<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hlu85ipeu.css';
import '../../css/m/mt_2fh6gf.css';
import '../../css/g/gskxdgb5q.css';
import '../../css/n/ngtkgebfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hlu85ipeu"/><path class="mt_2fh6gf"/><path class="gskxdgb5q"/><path class="ngtkgebfq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-start-outline" {...props}></Icon>
