<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pkzq9s5pz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pkzq9s5pz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:loader-pinwheel-solid" {...props}></Icon>
