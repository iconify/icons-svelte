<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pbdhi2j9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pbdhi2j9o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:idno-dark" {...props}></Icon>
