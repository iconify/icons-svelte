<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h10wy6krm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="h10wy6krm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:ghosting-light" {...props}></Icon>
