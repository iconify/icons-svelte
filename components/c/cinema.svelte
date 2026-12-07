<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vk18oilwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vk18oilwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:cinema" {...props}></Icon>
