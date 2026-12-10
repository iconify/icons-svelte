<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w82pnvb1f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="w82pnvb1f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:regex" {...props}></Icon>
