<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sb8imz8rs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sb8imz8rs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chevrons-from-axis-dashed-horizontal" {...props}></Icon>
