<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/px18sdbdx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="px18sdbdx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:filter-funnel-off" {...props}></Icon>
