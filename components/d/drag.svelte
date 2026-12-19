<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awz1cxa_x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awz1cxa_x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drag" {...props}></Icon>
