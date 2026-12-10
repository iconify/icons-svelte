<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bp_v5z8lr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="bp_v5z8lr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:copy-plus-fill" {...props}></Icon>
