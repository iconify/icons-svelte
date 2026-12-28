<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mohw34bhv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mohw34bhv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:leather-off" {...props}></Icon>
