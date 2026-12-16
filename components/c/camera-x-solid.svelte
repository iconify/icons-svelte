<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uw49-ubdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uw49-ubdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:camera-x-solid" {...props}></Icon>
