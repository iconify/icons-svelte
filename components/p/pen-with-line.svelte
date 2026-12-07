<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kg9x0evnq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="kg9x0evnq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pen-with-line" {...props}></Icon>
