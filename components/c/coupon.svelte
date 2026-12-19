<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yl2adcbil.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yl2adcbil"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:coupon" {...props}></Icon>
