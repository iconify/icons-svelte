<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0g3zjxxh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0g3zjxxh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-2-bold" {...props}></Icon>
