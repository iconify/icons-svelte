<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o23sb5j0r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o23sb5j0r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:automattic-logo" {...props}></Icon>
