<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k-z_oe9ml.css';
import '../../css/z/z_6rxid7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k-z_oe9ml"/><path class="z_6rxid7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:toggle-on-duo-stroke" {...props}></Icon>
