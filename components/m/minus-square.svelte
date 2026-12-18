<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggim-7wxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ggim-7wxz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:minus-square" {...props}></Icon>
