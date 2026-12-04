<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n04yx2bcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n04yx2bcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:prusa-xl-enclosure" {...props}></Icon>
