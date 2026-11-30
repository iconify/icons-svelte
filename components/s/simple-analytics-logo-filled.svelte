<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u1798kbvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u1798kbvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:simple-analytics-logo-filled" {...props}></Icon>
