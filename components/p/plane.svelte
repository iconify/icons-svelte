<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oziejpbun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oziejpbun"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:plane" {...props}></Icon>
