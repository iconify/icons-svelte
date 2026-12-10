<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qkkn2novd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="qkkn2novd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:route-thin" {...props}></Icon>
