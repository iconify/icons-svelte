<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/myxf991ym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="myxf991ym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-in-down-left-s" {...props}></Icon>
