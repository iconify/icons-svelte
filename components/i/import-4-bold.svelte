<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfj-hlnpq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfj-hlnpq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:import-4-bold" {...props}></Icon>
