<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mlwcibaod.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mlwcibaod"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-arrow-left" {...props}></Icon>
