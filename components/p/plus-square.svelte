<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/es0hz10ey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="es0hz10ey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-square" {...props}></Icon>
