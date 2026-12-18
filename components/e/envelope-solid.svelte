<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvgwaacay.css';
import '../../css/s/szk_8nmlc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvgwaacay"/><path class="szk_8nmlc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:envelope-solid" {...props}></Icon>
