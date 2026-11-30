<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tcuzmwbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="tcuzmwbzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:glider-circles-in-3x3-grid" {...props}></Icon>
