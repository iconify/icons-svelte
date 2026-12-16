<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r4s0wkbbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r4s0wkbbc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:binance" {...props}></Icon>
