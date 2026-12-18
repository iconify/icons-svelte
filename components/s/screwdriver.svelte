<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ap2i5ccbr.css';
import '../../css/b/b1kxq6y2s.css';
import '../../css/w/washhhbtm.css';
import '../../css/x/xffo-f8fb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ap2i5ccbr"/><path class="b1kxq6y2s"/><path class="washhhbtm"/><path class="xffo-f8fb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:screwdriver" {...props}></Icon>
