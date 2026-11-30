<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/chhoy3bgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="chhoy3bgr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codeigniter-logo" {...props}></Icon>
