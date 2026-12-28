<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2w5ae64m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="z2w5ae64m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:idno-light" {...props}></Icon>
