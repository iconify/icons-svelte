<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-8w8j60m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-8w8j60m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:camera-check-solid" {...props}></Icon>
