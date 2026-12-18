<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v1fvvgbin.css';
import '../../css/l/l3j6icb_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v1fvvgbin"/><path class="l3j6icb_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-duo-stroke" {...props}></Icon>
