<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/r/rgevs3hxh.css';
import '../../css/b/buvpb7l3t.css';
import '../../css/w/wj9ja5b1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="rgevs3hxh"/><path class="buvpb7l3t"/><path class="wj9ja5b1y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:panel-right-open" {...props}></Icon>
