<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b_iz0pigm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="b_iz0pigm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:glider-pattern-in-3x3-grid" {...props}></Icon>
