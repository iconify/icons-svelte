<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/anu-h70fq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="anu-h70fq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:bytesized-hosting-light" {...props}></Icon>
