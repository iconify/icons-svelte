<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pufif8bmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pufif8bmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:plus-small" {...props}></Icon>
