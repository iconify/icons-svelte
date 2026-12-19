<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/aitm6ybsj.css';
import '../../css/f/f0bgmww7u.css';
import '../../css/x/xrjqkkijb.css';
import '../../css/l/l_5aqvbvo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="aitm6ybsj"/><path class="f0bgmww7u"/><path class="xrjqkkijb"/><path class="l_5aqvbvo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-outline" {...props}></Icon>
