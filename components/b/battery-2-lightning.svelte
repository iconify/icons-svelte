<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lfmc6-bst.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lfmc6-bst"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-lightning" {...props}></Icon>
