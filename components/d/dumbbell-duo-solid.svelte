<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv70sbcdc.css';
import '../../css/l/lbe23mbht.css';
import '../../css/c/czkn-acbl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sv70sbcdc"/><path class="lbe23mbht"/><path class="czkn-acbl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:dumbbell-duo-solid" {...props}></Icon>
