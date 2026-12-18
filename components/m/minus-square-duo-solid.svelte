<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lr7zz2fgi.css';
import '../../css/o/om_lfo6lx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7zz2fgi"/><path class="om_lfo6lx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:minus-square-duo-solid" {...props}></Icon>
