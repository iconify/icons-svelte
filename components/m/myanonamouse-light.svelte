<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ux-lr511k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ux-lr511k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:myanonamouse-light" {...props}></Icon>
