<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i1o95zhko.css';
import '../../css/l/losky_bho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i1o95zhko"/><path class="losky_bho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-on-duo-stroke" {...props}></Icon>
