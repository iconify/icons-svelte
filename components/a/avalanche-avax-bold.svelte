<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s0hvosbyb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s0hvosbyb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:avalanche-avax-bold" {...props}></Icon>
