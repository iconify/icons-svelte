<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/i/i1wo1ab4u.css';
import '../../css/j/j06awobqi.css';
import '../../css/x/xraunw90m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="i1wo1ab4u"/><path class="j06awobqi"/><path class="xraunw90m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:tag-remove" {...props}></Icon>
