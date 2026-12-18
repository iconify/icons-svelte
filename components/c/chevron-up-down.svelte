<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ei6_kob8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ei6_kob8e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-up-down" {...props}></Icon>
