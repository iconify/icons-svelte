<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g0t3_cchy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="g0t3_cchy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:centered-text" {...props}></Icon>
