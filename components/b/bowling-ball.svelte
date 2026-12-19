<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fl7tnmmga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fl7tnmmga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bowling-ball" {...props}></Icon>
