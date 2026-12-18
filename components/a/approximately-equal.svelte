<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/alrf3jc-g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="alrf3jc-g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:approximately-equal" {...props}></Icon>
