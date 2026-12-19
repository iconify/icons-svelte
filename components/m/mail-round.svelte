<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vc9t36ika.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vc9t36ika"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-round" {...props}></Icon>
