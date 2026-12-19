<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tdt-2cbyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tdt-2cbyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-ipo" {...props}></Icon>
