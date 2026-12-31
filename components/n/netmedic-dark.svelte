<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k08cg-bxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="k08cg-bxz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:netmedic-dark" {...props}></Icon>
