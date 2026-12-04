<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/in-e4h-er.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":458,"height":218};
const content = `<path class="in-e4h-er"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:gmm-grammy" {...props}></Icon>
