<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tazj1g0fu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tazj1g0fu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:currency-dollar-simple" {...props}></Icon>
