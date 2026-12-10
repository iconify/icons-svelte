<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ov9_b9xmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ov9_b9xmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:tambourine-fill" {...props}></Icon>
