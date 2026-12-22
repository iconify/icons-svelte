<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/y/ycc6adqyh.css';
import '../../css/s/siuuzia-n.css';
import '../../css/j/jzmp5df2a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ycc6adqyh"/><path class="siuuzia-n"/><path class="jzmp5df2a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:badge-percent" {...props}></Icon>
