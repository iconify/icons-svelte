<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iy27wb4ez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="iy27wb4ez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-portico-light" {...props}></Icon>
