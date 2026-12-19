<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yi6yip8-m.css';
import '../../css/y/yt70zc7ng.css';
import '../../css/f/fzuq9rbnr.css';
import '../../css/h/hspdd90sk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yi6yip8-m"/><path class="yt70zc7ng"/><path class="fzuq9rbnr"/><path class="hspdd90sk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:book-2-outline" {...props}></Icon>
