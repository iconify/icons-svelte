<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kyu37td2s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="kyu37td2s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:funnel-plus" {...props}></Icon>
