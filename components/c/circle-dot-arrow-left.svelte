<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cphxoeb7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cphxoeb7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-arrow-left" {...props}></Icon>
