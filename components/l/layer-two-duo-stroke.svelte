<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ojcoecnuj.css';
import '../../css/u/u6dur30mq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ojcoecnuj"/><path class="u6dur30mq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-two-duo-stroke" {...props}></Icon>
