<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhvqx7bsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhvqx7bsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-calendar-heatmap" {...props}></Icon>
