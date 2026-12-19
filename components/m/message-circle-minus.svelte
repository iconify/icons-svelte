<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/up4bxbb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="up4bxbb_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-minus" {...props}></Icon>
