<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t8h26bcza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t8h26bcza"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-bold" {...props}></Icon>
