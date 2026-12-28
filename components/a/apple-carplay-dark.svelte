<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwdnpritx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jwdnpritx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:apple-carplay-dark" {...props}></Icon>
