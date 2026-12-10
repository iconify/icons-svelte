<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p25_h_58s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="p25_h_58s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-arrow-down" {...props}></Icon>
