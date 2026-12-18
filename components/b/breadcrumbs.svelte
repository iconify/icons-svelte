<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hsi8j4dhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hsi8j4dhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:breadcrumbs" {...props}></Icon>
