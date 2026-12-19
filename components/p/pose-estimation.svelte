<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xmbzm4bdv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xmbzm4bdv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pose-estimation" {...props}></Icon>
