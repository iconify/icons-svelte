<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqf8wubjt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wqf8wubjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-2-ccw" {...props}></Icon>
