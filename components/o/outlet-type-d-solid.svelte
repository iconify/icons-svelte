<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mvu8jfbgy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mvu8jfbgy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-d-solid" {...props}></Icon>
