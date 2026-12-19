<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kaq-0dvvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kaq-0dvvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-corner-arrow-down-right" {...props}></Icon>
