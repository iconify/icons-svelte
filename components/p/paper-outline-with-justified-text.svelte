<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xzti_oblq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="xzti_oblq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:paper-outline-with-justified-text" {...props}></Icon>
