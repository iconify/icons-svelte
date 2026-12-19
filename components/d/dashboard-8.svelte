<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/la6887lre.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="la6887lre"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dashboard-8" {...props}></Icon>
