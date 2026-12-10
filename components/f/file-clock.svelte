<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cv6t504zt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cv6t504zt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-clock" {...props}></Icon>
