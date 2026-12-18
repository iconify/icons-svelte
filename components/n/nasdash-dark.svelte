<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ck9n_0vnm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ck9n_0vnm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:nasdash-dark" {...props}></Icon>
