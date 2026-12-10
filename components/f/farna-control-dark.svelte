<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qbbeqjkfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="qbbeqjkfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:farna-control-dark" {...props}></Icon>
