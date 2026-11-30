<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lw6f1mmli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lw6f1mmli"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:julia-logo" {...props}></Icon>
