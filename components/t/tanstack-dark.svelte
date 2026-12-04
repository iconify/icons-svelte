<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b94z-ac5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":64.04,"height":83.84};
const content = `<path class="b94z-ac5k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:tanstack-dark" {...props}></Icon>
