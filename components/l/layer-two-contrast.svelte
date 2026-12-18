<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z3rjcccxv.css';
import '../../css/k/kd42674nu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z3rjcccxv"/><path class="kd42674nu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-two-contrast" {...props}></Icon>
