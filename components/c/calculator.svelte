<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/weibq3bwb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="weibq3bwb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calculator" {...props}></Icon>
