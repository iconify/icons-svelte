<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bi4u99bhm.css';
import '../../css/h/hb42fu14n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bi4u99bhm"/><path class="hb42fu14n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:credit-card-duo-stroke" {...props}></Icon>
