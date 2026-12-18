<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ip2xqcbyg.css';
import '../../css/k/kd2bmubfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ip2xqcbyg"/><path class="kd2bmubfm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-scale-solid" {...props}></Icon>
