<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/futh3r-ac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="futh3r-ac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dashboard-6" {...props}></Icon>
