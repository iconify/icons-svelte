<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/td_6subsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="td_6subsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:arrows-from-axis-vertical" {...props}></Icon>
