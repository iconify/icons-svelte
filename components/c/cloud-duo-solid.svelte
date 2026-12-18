<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pg3p77znv.css';
import '../../css/r/r2x_kgbzr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pg3p77znv"/><path class="r2x_kgbzr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-duo-solid" {...props}></Icon>
