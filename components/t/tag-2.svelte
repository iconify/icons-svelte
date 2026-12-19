<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/c/c-s4z5hxk.css';
import '../../css/y/ylax5-j2b.css';
import '../../css/d/dibtb6b1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="c-s4z5hxk"/><path class="ylax5-j2b"/><path class="dibtb6b1s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-2" {...props}></Icon>
