<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dx8qfkh9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dx8qfkh9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:dashboard-square-01" {...props}></Icon>
