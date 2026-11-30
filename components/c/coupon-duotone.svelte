<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k4ukyubjp.css';
import '../../css/v/v11ewjbes.css';
import '../../css/s/skzpazofm.css';
import '../../css/j/jvagqbjyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="k4ukyubjp"/><path class="k4ukyubjp"/><path class="v11ewjbes"/><path class="skzpazofm"/><path class="jvagqbjyq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:coupon-duotone" {...props}></Icon>
