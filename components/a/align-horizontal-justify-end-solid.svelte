<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m68-p005h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m68-p005h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:align-horizontal-justify-end-solid" {...props}></Icon>
