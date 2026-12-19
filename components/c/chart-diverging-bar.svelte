<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gatoz777x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gatoz777x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-diverging-bar" {...props}></Icon>
