<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wsvlmf5oy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wsvlmf5oy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:dribbble-solid" {...props}></Icon>
