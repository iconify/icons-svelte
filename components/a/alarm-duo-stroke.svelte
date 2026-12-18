<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ri7eyjcjv.css';
import '../../css/b/bfr--nb5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ri7eyjcjv"/><path class="bfr--nb5p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alarm-duo-stroke" {...props}></Icon>
