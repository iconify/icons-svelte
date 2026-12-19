<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ib7ul5jek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ib7ul5jek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-square-bold" {...props}></Icon>
