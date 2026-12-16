<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/si4l162ci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="si4l162ci"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:coughing-face-with-spittle-in-circle-outline" {...props}></Icon>
