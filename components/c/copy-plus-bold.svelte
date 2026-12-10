<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x962x8b2n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="x962x8b2n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:copy-plus-bold" {...props}></Icon>
