<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jrr0fmb-c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jrr0fmb-c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:nasdash-light" {...props}></Icon>
