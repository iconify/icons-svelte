<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r_h4v0zuc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r_h4v0zuc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:versus" {...props}></Icon>
