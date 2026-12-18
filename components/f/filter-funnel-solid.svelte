<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/ssq97mw1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ssq97mw1h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-funnel-solid" {...props}></Icon>
