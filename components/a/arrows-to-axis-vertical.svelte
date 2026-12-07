<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r-wafu_8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r-wafu_8f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:arrows-to-axis-vertical" {...props}></Icon>
