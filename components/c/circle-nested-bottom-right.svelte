<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aawzj5ahm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aawzj5ahm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-nested-bottom-right" {...props}></Icon>
