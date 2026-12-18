<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k5e7z3bvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k5e7z3bvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:plane-dollar" {...props}></Icon>
