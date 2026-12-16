<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m4kyaobci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m4kyaobci"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:abacus-solid" {...props}></Icon>
