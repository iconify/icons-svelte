<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze5-yccwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ze5-yccwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:angry-face-in-circle" {...props}></Icon>
