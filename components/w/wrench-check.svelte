<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b3vm1k5sl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b3vm1k5sl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wrench-check" {...props}></Icon>
