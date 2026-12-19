<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t5t1kpfyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t5t1kpfyo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:apple-outline" {...props}></Icon>
