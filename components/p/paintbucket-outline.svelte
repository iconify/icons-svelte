<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/y0e4crbnv.css';
import '../../css/m/me059tb3a.css';
import '../../css/v/v947980qk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y0e4crbnv"/><path class="me059tb3a"/><path class="v947980qk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paintbucket-outline" {...props}></Icon>
