<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qc_mfwb1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="qc_mfwb1w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:neutral-face-in-circle-outline" {...props}></Icon>
