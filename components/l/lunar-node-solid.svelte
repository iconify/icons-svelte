<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/znw85yglz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="znw85yglz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:lunar-node-solid" {...props}></Icon>
