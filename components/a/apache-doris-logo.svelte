<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwu711-dg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fwu711-dg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-doris-logo" {...props}></Icon>
