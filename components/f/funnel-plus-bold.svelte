<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mc5oh6egm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="mc5oh6egm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:funnel-plus-bold" {...props}></Icon>
