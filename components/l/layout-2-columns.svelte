<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wshzdpbbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wshzdpbbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-columns" {...props}></Icon>
