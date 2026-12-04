<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zlyb5wb4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="zlyb5wb4l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:sable-matrix-light" {...props}></Icon>
