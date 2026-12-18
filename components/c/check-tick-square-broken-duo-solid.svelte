<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lr7zz2fgi.css';
import '../../css/o/obbr50d7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7zz2fgi"/><path class="obbr50d7z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square-broken-duo-solid" {...props}></Icon>
