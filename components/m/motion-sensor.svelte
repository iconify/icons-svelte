<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e_i5x_5wg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e_i5x_5wg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:motion-sensor" {...props}></Icon>
