<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lr7zz2fgi.css';
import '../../css/i/iev7wk9-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7zz2fgi"/><path class="iev7wk9-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square-duo-solid" {...props}></Icon>
