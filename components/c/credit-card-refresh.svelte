<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hn1wb4bdh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hn1wb4bdh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:credit-card-refresh" {...props}></Icon>
