<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jpyc7-s4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jpyc7-s4b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:check-circle-dashed" {...props}></Icon>
