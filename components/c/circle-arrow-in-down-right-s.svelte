<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tph6vji2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tph6vji2j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-down-right-s" {...props}></Icon>
