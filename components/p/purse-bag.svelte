<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dngz5cbnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dngz5cbnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:purse-bag" {...props}></Icon>
