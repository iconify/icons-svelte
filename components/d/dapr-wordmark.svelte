<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vgqh9qb9o.css';
import '../../css/z/zie2xgb9x.css';
import '../../css/i/i5i7qukic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="vgqh9qb9o"/><path class="zie2xgb9x"/><path class="i5i7qukic"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:dapr-wordmark" {...props}></Icon>
