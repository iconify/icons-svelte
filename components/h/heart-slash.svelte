<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/coufn3umi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="coufn3umi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:heart-slash" {...props}></Icon>
