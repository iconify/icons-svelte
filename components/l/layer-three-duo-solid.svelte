<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uuyz62ccv.css';
import '../../css/b/b0l5yx2ie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uuyz62ccv"/><path class="b0l5yx2ie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-three-duo-solid" {...props}></Icon>
