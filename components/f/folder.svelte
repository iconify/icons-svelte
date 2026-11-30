<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kt4ex0b_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kt4ex0b_d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder" {...props}></Icon>
