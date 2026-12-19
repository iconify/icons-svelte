<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yotjn3fdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yotjn3fdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-triangle-down" {...props}></Icon>
