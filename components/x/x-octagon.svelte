<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r1r6o6wzp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="r1r6o6wzp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:x-octagon" {...props}></Icon>
