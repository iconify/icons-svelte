<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k1mgt7yfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k1mgt7yfu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-donut" {...props}></Icon>
