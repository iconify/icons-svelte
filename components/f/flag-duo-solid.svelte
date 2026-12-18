<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ow4i7ub4e.css';
import '../../css/c/cjut2_b3i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ow4i7ub4e"/><path class="cjut2_b3i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:flag-duo-solid" {...props}></Icon>
