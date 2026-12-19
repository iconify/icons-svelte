<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmsqwjbhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmsqwjbhb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-trending-up" {...props}></Icon>
