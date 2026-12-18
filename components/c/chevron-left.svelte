<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zl9wo2nyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zl9wo2nyn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-left" {...props}></Icon>
