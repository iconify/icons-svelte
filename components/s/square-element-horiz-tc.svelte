<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xgr-hlb9y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xgr-hlb9y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-tc" {...props}></Icon>
