<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qbp2ccbid.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="qbp2ccbid"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clipboard-x-thin" {...props}></Icon>
