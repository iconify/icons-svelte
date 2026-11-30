<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a49bcw2uz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a49bcw2uz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gurobi-logo-filled" {...props}></Icon>
