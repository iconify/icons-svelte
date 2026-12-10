<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hxu7-3o8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="hxu7-3o8e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:klique-dark" {...props}></Icon>
