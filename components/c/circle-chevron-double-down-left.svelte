<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pc3wlwbjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pc3wlwbjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-double-down-left" {...props}></Icon>
