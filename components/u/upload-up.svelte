<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dr65ugbrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dr65ugbrj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-up" {...props}></Icon>
