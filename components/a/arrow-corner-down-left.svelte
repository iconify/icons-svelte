<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xd666jbnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xd666jbnk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-down-left" {...props}></Icon>
