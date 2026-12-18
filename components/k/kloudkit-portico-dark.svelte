<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oquvhybhi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="oquvhybhi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-portico-dark" {...props}></Icon>
