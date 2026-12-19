<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ha28jebhe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ha28jebhe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tether-usdt-bold" {...props}></Icon>
