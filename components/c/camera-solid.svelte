<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vdy6zqbof.css';
import '../../css/l/lnfserj5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vdy6zqbof"/><path clip-rule="evenodd" class="lnfserj5n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:camera-solid" {...props}></Icon>
