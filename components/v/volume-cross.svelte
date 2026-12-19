<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/r/rr3xuwjwo.css';
import '../../css/t/ti0dqbbmo.css';
import '../../css/l/lcqfbjbyj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="rr3xuwjwo"/><path class="ti0dqbbmo"/><path class="lcqfbjbyj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-cross" {...props}></Icon>
