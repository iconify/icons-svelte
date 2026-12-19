<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pyo4371yl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pyo4371yl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:line-arrow-down-bold" {...props}></Icon>
