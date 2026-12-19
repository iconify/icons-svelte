<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/znwwhbb-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="znwwhbb-d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-big-arrow-right" {...props}></Icon>
