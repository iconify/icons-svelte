<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dzolyxbhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dzolyxbhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:rectangle-horizontal-plus" {...props}></Icon>
