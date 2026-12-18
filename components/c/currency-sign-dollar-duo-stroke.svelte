<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwo-9rhhi.css';
import '../../css/p/peugvslri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwo-9rhhi"/><path class="peugvslri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:currency-sign-dollar-duo-stroke" {...props}></Icon>
