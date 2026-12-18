<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pu86t4tkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="pu86t4tkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:map-pin-solid" {...props}></Icon>
