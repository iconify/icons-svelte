<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e2jz72p7h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e2jz72p7h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-right-2" {...props}></Icon>
