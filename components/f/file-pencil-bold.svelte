<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwiun7n-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="lwiun7n-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-pencil-bold" {...props}></Icon>
