<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ke942bg3w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ke942bg3w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sauce-labs-logo" {...props}></Icon>
