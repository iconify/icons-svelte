<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opvfnac1l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="opvfnac1l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-candlestick-no-axes" {...props}></Icon>
